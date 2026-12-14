# Proposal: ahead-of-time kernel bundles, so no kernel source ships or touches disk

Status: **Draft, for team review**. Nothing is implemented yet.

## Context
Today OCCA JIT-compiles kernels and leaves every stage of the source in `$OCCA_CACHE_DIR/cache/<hash>/`:
- `*.raw_source.cpp`: the OKL plus the header
- `*.source.cpp`: the translated CUDA/HIP/C++
- `launcher_source.cpp`: the host launcher
- `string_source.cpp`: written by `buildKernelFromString`
- `build.json`: holds props, defines and absolute dependency paths

These files are written in `launchedModeDevice_t::buildKernel` (src/occa/internal/core/launchedDevice.cpp:88), `serial::device::buildKernel` (src/occa/internal/modes/serial/device.cpp:274-304) and `io::cacheFile` (src/occa/internal/io/cache.cpp:64). Even a cache hit needs the source, because `device::buildKernel` hashes it with `hashFile(realFilename)` (src/core/device.cpp:391).

**Goal:** an app shipped to end users carries no OKL, CUDA, HIP or C++ kernel source, and never writes any at runtime. Targets are a fixed set of architectures known at build time. Backends: CUDA, HIP, Serial/OpenMP. Each kernel has a small fixed set of props/defines combinations.

**Why not encryption:** the decryption key has to ship inside the binary, and nvcc, hipcc and g++ need the plaintext on disk while they compile, so encryption only hides files from casual browsing. Compiling ahead of time keeps the source out of the shipped app altogether.

## Approach: compile kernel bundles at build time and embed them in the app

### 1. Bundle key: reuse OCCA's existing kernel hash
`kernelHash = device.hash() ^ mode.kernelHash(props) ^ kernelHeaderHash(props) ^ sourceHash` (src/core/device.cpp:322). The CUDA and HIP device hashes are now architecture-only (the recent change that removed the UUID), and the serial hash is `"host"` plus the host architecture through `versionedHash`. That makes the hash reproducible at build time.

- The bundle stores `logicalName -> sourceHash`, where logicalName is the kernel file's path relative to the kernel dir. It also stores `kernelHash -> artifacts`.
- At runtime, `device::buildKernel(filename, name, props)` first checks the registered bundles for `filename`. If one has it, it uses the stored sourceHash instead of `hashFile`, calls `setupKernelInfo` as usual, skips `applyDependencyHash`, and looks up `kernelHash`. Props mismatches therefore still miss correctly, with no new hashing scheme.

### 2. Bundle contents, per kernel variant
- The device binary: a CUDA cubin (`-cubin`, which is already the default; never PTX, because PTX is nearly source), a HIP code object, or the serial `.so`.
- The `launcher_binary` `.so` (CUDA and HIP).
- Sanitized `build.json` and `launcher_build.json`. Keep only `kernel/metadata` (argument types, which the launcher needs) and the hashes. Drop `kernel/dependencies` paths, defines and props text.
- Binaries are built without `-g`/`-G`/`-lineinfo`, and host `.so` files are stripped (`-s`). The bundler warns if those flags are present.

### 3. Build-time tool: `occa bundle` (new subcommand in src/occa/internal/bin/occa.cpp)
- Input is a manifest JSON listing kernels (file, kernel names, props variants) and targets (`{mode: CUDA, arch: sm_80}`, `{mode: HIP, arch: gfx90a}`, `{mode: Serial}`).
- It runs the existing pipeline (`parseFile`, `compileKernel`, the serial compile) into a private temp cache dir, collects the artifacts above, and then deletes the temp dir.
- **No GPU on the build machine:** add a "compile-only" device path. Construct a mode device from props `{arch}` without initializing the driver, and add a `compileOnly` flag that skips `cuModuleLoad`/`hipModuleLoad`. The `hash()` overrides only read `archMajorVersion`/`archMinorVersion`/`arch`, which can be set from props. This is the largest refactor risk; we can phase it so the first version requires the target GPU at bundle time.
- Output: a generated `kernels_bundle.cpp` with `static const unsigned char[]` blobs and a static initializer that calls `occa::bundle::registerBundle(...)`, so everything links into the app and no files ship.
- CMake helper `occa_add_kernel_bundle(<target> MANIFEST kernels.json)` in cmake/ runs `occa bundle` as a custom command and adds the generated .cpp to the target. The kernel sources are inputs to the build only.

### 4. Runtime loading from memory
- New `src/occa/internal/core/bundle.{hpp,cpp}`: a registry keyed by logicalName and kernelHash, plus a public `include/occa/core/bundle.hpp` exposing `registerBundle` for the generated code.
- CUDA: add `cuModuleLoadData` (and a polyfill stub in src/occa/internal/modes/cuda/polyfill.hpp) and use it when the artifact is in memory, at cuda/device.cpp:238, 353 and 411.
- HIP: same with `hipModuleLoadData` (hip/device.cpp:208, 327).
- Host `.so` (serial kernels and launchers): `dlopen` needs a path. On Linux use `memfd_create` + `dlopen("/proc/self/fd/N")`. Elsewhere, write to a 0700 temp file, `dlopen` it, then `unlink` it. Only compiled binaries ever touch disk. Put this in `sys::dlopenFromMemory` in src/occa/internal/utils/sys.cpp.
- Refactor `launchedModeDevice_t::buildKernel` so the "found binary" branch (launchedDevice.cpp:101-136) takes an artifact source that is either a file path or an in-memory bundle entry. Do the same for `buildLauncherKernel` and `serial::device::buildKernelFromBinary`.

### 5. Strict mode: never JIT
- Add the setting `kernel/bundled_only` (env `OCCA_BUNDLED_ONLY=1`). When a kernel isn't in a bundle, error out with the key, without falling back to JIT. Apps that ship should enable it so a props typo can't silently look for source.
- Bundle hits never write anything to `OCCA_CACHE_DIR`.

### 6. Cheap interim mode for dev and cluster use (optional, small)
`OCCA_PURGE_SOURCE=1` deletes `*.raw_source.*`, `*.source.cpp`, `launcher_source.cpp` and `string_source.cpp` right after a successful compile, and strips dependency paths from `build.json`. To keep cache hits working without the source, it also writes `source_hash` into a small index. This does not protect against an attacker watching the cache dir during the compile.

## Critical files
- src/core/device.cpp: the bundle lookup in `buildKernel`/`buildKernelFromString`
- src/occa/internal/core/launchedDevice.cpp: the artifact-from-memory path
- src/occa/internal/modes/{cuda,hip,serial}/device.cpp: loading from memory, and compile-only mode
- src/occa/internal/utils/sys.cpp: `dlopenFromMemory`
- src/occa/internal/bin/occa.cpp: `occa bundle`
- New: src/occa/internal/core/bundle.{hpp,cpp}, include/occa/core/bundle.hpp, cmake/OccaBundle.cmake

## Verification
- Unit test: bundle `examples/cpp/01_add_vectors` for Serial (runs in CI on macOS and Linux). Register the bundle, set `OCCA_BUNDLED_ONLY=1`, point `OCCA_CACHE_DIR` at an empty temp dir and delete the .okl file. The kernel must run with correct results, and the cache dir must contain no `*.cpp`/`*.okl` (ideally no files at all).
- Negative test: a props variant missing from the bundle in strict mode gives a clear error.
- CUDA and HIP: the same test on a GPU node. Also bundle sm_80 + sm_90 on one machine and check that each arch picks its own entry.
- Audit: run `strings` on the built app for distinctive kernel identifiers or comments, and `cuobjdump -ptx` must show no PTX.
- Regression: the existing `tests/` suite with bundles unused, so JIT behaviour is unchanged.

## Open questions for review
- Does the bundle key rely too heavily on reproducing `kernelHash` exactly? The alternative is an explicit `(logicalName, variant)` key, which is more robust but needs a new API.
- Should the first version require the target GPU at bundle time, or must compile-only mode (no driver initialized) land from the start?
- On macOS and Windows, is a briefly written, then unlinked, temp `.so` acceptable for launchers? Or should launchers be statically linked into the app instead (more build complexity, because launcher symbol names collide)?
- Should we also ship the optional `OCCA_PURGE_SOURCE` mode (section 6), or focus only on bundles?
