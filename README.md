# pixtreme.infer

This repository owns the distribution `pixtreme-infer` and its import package
`pixtreme.infer`. It provides the architecture-independent Frame boundary, shared inference
contracts, shared verification, recipe identity, and static dispatch used by architecture
distributions.

The wheel owns only the `pixtreme/infer/` subtree. The namespace root
`pixtreme/__init__.py` remains owned by
[pixtreme](https://github.com/sync-dev-org/pixtreme). Architecture implementations are
maintained and distributed separately as architecture distributions.

## Capabilities

The base dependency is `pixtreme>=3.14.2`. Optional capabilities are separated by extra:

- `verify`: device telemetry (`nvidia-ml-py`) and RGB comparison (NumPy) for the shared
  verification tools. Install with `python -m pip install "pixtreme-infer[verify]"`
  before using these operations. Other verification operations and comparison summaries
  can be used without these optional packages.

The core does not depend on TensorRT or torch. Architecture distributions build and run
TensorRT engines through tensoracle and declare TensorRT and tensoracle as their own
dependencies.

Core-only installation exposes the shared contracts and gives an actionable error when a
known architecture distribution is absent. The core does not eagerly import architecture
implementations.

## Windows Python usage

On Windows, before using a shared-library module by name from Python, import that
module's Python package (for example, `import pixtreme.infer.cda_vsr`).
The package registers the DLL directories of the module and its dependencies. In a
process where they are not registered, named creation and queries can fail with an
entry-library loading error (`entry library ... could not be loaded`).

## Development

The standalone C++ SDK is in `cpp/`; the Python project and its environment are in
`python/` and `python/.venv`. Run Python development commands from `python/`:

```console
cd python
uv sync --all-extras --no-install-project
uv pip install --no-deps --reinstall-package pixtreme-infer .
uv lock --check
CUDA_VISIBLE_DEVICES='' uv run --no-sync python -m pytest -q
uv run --no-sync mypy
uv run --no-sync ruff check src tests tools
uv run --no-sync ruff format --check src tests tools
uv build --wheel
```

The environment holds `pixtreme-infer` as an installed wheel, not an editable install,
because the `pixtreme` package itself comes from the `pixtreme` wheel. `uv sync` removes
that wheel, so run the first two commands again after `uv sync` and after changing the
Python or C++ source, and pass `--no-sync` to `uv run`.

The C++ build takes its C and C++ dependencies from Conan with the recipe and lock in `cpp/`,
including pixtreme's prebuilt C and C++ SDK and shared library, the CUDA runtime,
and nlohmann_json for the private manifest reader. The installed SDK requires no JSON library.
ashiba fetches missing recipes from the private
`sync-dev-org/conan-recipes` Release using the host's `gh` login, verifies the archive
and locked revisions, and obtains pixtreme's SDK from its public Release. It also
uses prepared or restored CMake and Ninja binaries; their versions are declared once
in `cpp/conan/profiles/tools`. The host needs Python 3.12 or newer, GCC 14 on Linux
or Visual Studio 2022 with MSVC 19.44 on Windows, and the Conan CLI version pinned
in `python/pyproject.toml`. The SDK builds with C++20.

Build and test the standalone SDK from the repository root:

```console
uv tool install conan==2.34.0
uv tool install ashiba==0.22.0
ashiba prepare python --purpose test --release --stage all --baseline "$PWD/cpp/conan/baselines/manylinux_2_28.json" --conan-home "$HOME/.conan2" --output "$PWD/build/conan-tests"
ashiba prepare python --purpose cpp --conan-home "$HOME/.conan2" --output "$PWD/build/cpp" --offline --stage install
. ./build/cpp/conanbuild.sh
cd cpp
cmake --preset conan-release
cmake --build --preset conan-release
ctest --preset conan-release --output-on-failure
cd ..
```

Dependency preparation runs before CMake and stops on failure. Test builds use only
prepared recipes and binaries. To select another compiler, pass `--host-profile` and
`--build-profile`; the host profiles include the compiler base and `tools` in that order. Use
`linux-gcc-14-host` / `linux-gcc-14` on Linux. That profile uses `gcc-14` and
`g++-14` from `PATH`. To use GCC 14 from another installation, add the directory
containing its `gcc-14` and `g++-14` to `PATH`.
Use `windows-msvc194-host` / `windows-msvc194` with
`--baseline cpp/conan/baselines/windows-msvc194.json` on Windows. On Windows use cmd
and `call build\cpp\conanbuild.bat` instead of sourcing the shell script.
Use `CONAN_HOME` to choose the Conan home, or `--package-storage <absolute path>` to choose only
the package storage. When no storage path is provided, ashiba uses the selected
Conan home's `core.cache:storage_path` or its `p/` directory. Use the same values
when preparing and building tests.
Reuse the host's default Conan home and storage for normal development. Keep that
dependency cache when removing a completed build directory. Jobs that require
isolation restore the pinned binary generation into their own new home and storage.

Python build hooks use this same preparation, apply its complete build environment,
and pass a private toolchain and build directory to scikit-build-core. They do not
write C++ user presets. An sdist carries the locked shared recipes as
`ashiba-recipes/<name>/recipe.tgz` archives with the Conan export and export sources.
Building from an sdist requires no `gh` login. Before a release build, an authenticated host
process prepares native dependencies with job-private absolute `CONAN_HOME` and
`ASHIBA_PACKAGE_STORAGE` paths, an explicit host/build profile pair and `--baseline`.
Development and Windows release preparation use
`ashiba prepare python --purpose wheel --release --stage all`: restore binaries,
then build and install missing regular dependencies on that host. Use purpose `test`
for the native test dependencies, including Catch2. The offline build uses the same
home and storage after preparation completes. CMake and Ninja must be cached or
restored; preparation stops when their binaries are missing and does not build them
from source.

The recipe archive and digest are in `cpp/conan/shared-recipes.json`; the binary
generation and importer commit are in `cpp/conan/binaries.json`. Accepted baseline
records are in `cpp/conan/baselines/`. The explicit `remotes = ["conancenter"]` in
`[tool.ashiba]` limits online graph, restore and install queries to ConanCenter. The Linux release uses the manylinux image and
digest declared in the development procedure, with
`linux-gcc-toolset-14-host` / `linux-gcc-toolset-14` profiles. Its authenticated host
runs `--release --stage fetch`, which checks that CMake and Ninja binaries are
cached before succeeding. Mount the job home, storage, source and preparation
output at the same absolute paths in the image. Inside the image, run
`ashiba prepare python --purpose wheel --release --stage install` with the same
inputs and baseline to build missing regular dependencies with the image's compiler.
That stage uses the exported recipes and restored binaries without authenticated
retrieval. ConanCenter recipes and public source/SDK downloads remain available.
After that install completes, build the wheel with `ASHIBA_MODE=offline` and
`ASHIBA_STAGE=install`. The image and wheel frontend receive no Git or gh credentials.
Keep local Git available for checkout builds so setuptools-scm can read the tags.
Disable Git's system/global configuration and interactive authentication, and include
a job-specific config with empty `credential.helper` and `core.askPass` values through
process-level `GIT_CONFIG_COUNT` / `include.path`. Do not pass gh authentication to the
build. Prepare an unpacked sdist in a separate new home using its declarations and
`ashiba-recipes/<name>/recipe.tgz` with the same platform-specific preparation stages, then build
offline without Git credentials. Keep `restore.json`,
baseline, image/profile/lock, wheel hashes and verification results together.
`ASHIBA_HOST_PROFILE`, `ASHIBA_BUILD_PROFILE` and `ASHIBA_PACKAGE_STORAGE` select the
profiles and storage for the preparation and build processes.
Use writable job directories and remove them after collecting the records.

The pixtreme Conan package unpacks the prebuilt `cuda-cpu` SDK from the Release on
Linux and Windows. CUDA remains the default backend. The
wheel never contains pixtreme: its library needs `libpixtreme.so.3` and finds it in the
installed `pixtreme` distribution, which must be at least the version whose SDK the build used.

The wheel includes the nanobind extension, C interface, header-only C++ wrapper,
CMake package and shared library under `pixtreme/infer/`. Module builds find the CMake package with
`pixtreme.infer.get_cmake_dir()` and link `pixtreme_infer::pixtreme_infer`. The SDK
uses the shared library supplied by the installed `pixtreme` distribution. The wheel
contains one shared library, `libpixtreme_infer.so.4`. Importing
`pixtreme.infer` loads its extension and shared library without initializing CUDA.

A native consumer declares the SDK dependency in its `CMakeLists.txt`:

```cmake
find_package(pixtreme_infer CONFIG REQUIRED)
target_link_libraries(my_module PRIVATE pixtreme_infer::pixtreme_infer)
```

Configure the consumer from the Python environment containing the installed wheels:

```console
cmake -S . -B build -Dpixtreme_infer_DIR="$(python -c 'import pixtreme.infer; print(pixtreme.infer.get_cmake_dir())')"
cmake --build build
```

The wheel's config finds pixtreme in the same environment. An explicit
`-Dpixtreme_DIR=...` takes priority when selecting a different pixtreme SDK.

The normal test suite does not require a GPU. Tests that require unavailable optional
dependencies skip with a reason.

## Version and release

Versions come from tags named `vX.Y.Z`. Each version is published to PyPI as a
`pixtreme-infer` wheel; there is no source distribution. Install it from PyPI. The GitHub
Release of each version tag holds the same wheel, the C and C++ SDK archive, and a
`SHA256SUMS` file covering both.

## C and C++ SDK through Conan

C and C++ consumers take the core SDK as a Conan 2 shared-library package. The public
`pixtreme-infer-sdk-X.Y.Z-manylinux_2_28_x86_64.tar.gz` archive contains
`libpixtreme_infer.so.4`, the C interface, the header-only C++ wrapper,
the CMake package, license files and `sdk.json`. Library, header and CMake bytes match the wheel.
Use C11 for C consumers and C++20 or later for C++ consumers.

Take both shared recipes from
[sync-dev-org/conan-recipes](https://github.com/sync-dev-org/conan-recipes#using-a-recipe),
following its authenticated GitHub API asset download instructions and checksum verification.
Their `from_source` options default to `False`, selecting the public prebuilt SDKs.
`<shared-recipes>` below is the extracted organization archive. Choose a pixtreme SDK version
that satisfies the shared core recipe's lower bound:

```console
conan export <shared-recipes>/recipes/pixtreme --version <pixtreme-version>
conan export <shared-recipes>/recipes/pixtreme-infer --version X.Y.Z
```

Require the core from the consumer's `conanfile.txt`. `CMakeDeps` generates the dependency
configuration files, and `CMakeToolchain` adds their directory to `CMAKE_PREFIX_PATH`:

```ini
[requires]
pixtreme-infer/X.Y.Z

[generators]
CMakeToolchain
CMakeDeps
```

```console
conan install . --output-folder build --build=missing
cmake -S . -B build -G Ninja -DCMAKE_TOOLCHAIN_FILE="$PWD/build/conan_toolchain.cmake" -DCMAKE_BUILD_TYPE=Release
cmake --build build
source build/conanrun.sh
./build/my_consumer
```

`conan install` uses your Conan profile; `conan profile detect` creates one in a new Conan
home. `--build=missing` only unpacks the two prebuilt SDK archives; neither recipe compiles
anything. Run the consumer in Conan's run environment (`build/conanrun.sh`, or the
`VirtualRunEnv` generator), which puts both packages' library directories on the loader path.
The core library is the same file as in the wheel and searches for `libpixtreme.so.3` only in
the wheel layout, so a consumer that calls only the core API does not find pixtreme without
that environment.
The consumer's `CMakeLists.txt` reads the configuration generated by `CMakeDeps`:
`find_package(pixtreme_infer CONFIG REQUIRED)` and link `pixtreme_infer::pixtreme_infer`,
which also links `pixtreme::pixtreme`. One process loads only one pixtreme library: do not
load the wheel's `libpixtreme.so.3` and the Conan package's in the same process.

To embed the core in a native library or application, build it from source with
`BUILD_SHARED_LIBS=OFF`. The default is ON; each build and installation contains one
form of the core, and both forms use `pixtreme_infer::pixtreme_infer`:

```console
uv tool install ashiba==0.22.0
ashiba prepare python --purpose test --release --stage all --baseline "$PWD/cpp/conan/baselines/manylinux_2_28.json" --conan-home "$HOME/.conan2" --output "$PWD/build/conan-tests"
ashiba prepare python --purpose test --conan-home "$HOME/.conan2" --output "$PWD/build/static" --offline --stage install
. ./build/static/conanbuild.sh
cmake -S cpp -B build/static -G Ninja -DCMAKE_TOOLCHAIN_FILE="$PWD/build/static/conan_toolchain.cmake" -DCMAKE_BUILD_TYPE=Release -DBUILD_SHARED_LIBS=OFF
cmake --build build/static
ctest --test-dir build/static --output-on-failure
cmake --install build/static --prefix "$PWD/static-sdk"
```

The installed static archive contains only the core's objects. The consumer's toolchain
provides pixtreme's CMake package and the `CUDAToolkit` module finder. With Conan, the
`cuda-toolkit` package supplies `cmake/FindCUDAToolkit.cmake` through `CMAKE_MODULE_PATH`.
Outside Conan, pass `-DCMAKE_MODULE_PATH=<cuda-package>/cmake` and
`-DCUDAToolkit_ROOT=<cuda-package>`. Add the installed SDK to `CMAKE_PREFIX_PATH`;
linking the public target also supplies pixtreme, `CUDA::cudart_static` and the required
system libraries. The installed package records no absolute dependency paths from the
core's build machine.

One process uses one core. A statically embedded core resolves only the module entries
supplied with `pixtreme_infer_module_entries_set`; an unlisted name returns
`PIXTREME_INFER_MODULE_NOT_FOUND` without opening a shared module. The wheel and Release
SDK archives contain the shared core, and wheel builds explicitly select it. The shared
Conan recipe builds the static core only from source (`from_source=True` with
`shared=False`) and rejects a static request for the prebuilt SDK.

## Native inference lifecycle

Architecture implementations that use common IO derive from `pixtreme::infer::CoreIoStatelessInference` or
`CoreIoTemporalInference` in `<pixtreme/infer/core.hpp>`. A constructor inspects the artifact
and publishes its contract without initializing CUDA or allocating GPU memory.
`prepare(device=None, stream=None)` rechecks that contract and acquires backend resources.
Inference accepts one `pixtreme.core.Frame`, named `pixtreme.NDArray` parameters, an optional
`reset` for temporal inference, and an explicit `stream` handle. Omitting the stream
uses the legacy default stream. Calls before preparation, after a failed preparation,
and after `close()` fail before backend work. `close()` is idempotent.

A Python context manager prepares a newly constructed model with default arguments
and closes it on exit. For an explicit stream, prepare before entering the context:

```python
import pixtreme as px

stream = px.cuda.stream_create(device="cuda:0", non_blocking=True)
model = px.infer.create_model("spanv2", {
    "weights": artifact, "precision": "fp16", "input_height": str(height),
    "input_width": str(width), "use_cuda_graph": "true",
})
model.prepare(device="cuda:0", stream=stream)
with model:
    result = model(frame, stream=stream, **gpu_parameters)
    stream.synchronize()
```

The architecture descriptor supplies the contract for those settings through the
core named API. `model.contract` is an
immutable copy of the C instance contract, including precision, fixed input shape,
scale, CUDA Graph selection, and temporal state bytes where applicable.

Auxiliary values use the names declared by the family. Pass `pixtreme.NDArray`
objects as keyword arguments; other values, including CuPy arrays, are rejected.
Wrap a DLPack producer explicitly with `pixtreme.NDArray.from_dlpack(array)`.
The C interface accepts name/`pixtreme_ndarray_t` pairs. C++ consumers can call
`model.run(frame, {{"motion", motion_array}}, stream)` with a `pixtreme::ndarray`.
Core and modules exchange CUDA pixels and arrays only as `pixtreme_frame_t` and
`pixtreme_ndarray_t`, and the public headers declare no DLPack types. The input
staging helper writes name/NDArray destinations, the output helper reads a
three-dimensional HWC NDArray, and a graph declaration lists its routes only. A module
chooses how its backend reads that storage; `pixtreme_ndarray_borrow` describes
module-allocated memory without copying it.
The core C ABI is 4.2. Its shared library is `libpixtreme_infer.so.4` on Linux and
`pixtreme_infer-4.dll` on Windows. Module entries must declare ABI major 4 and a
minor no newer than 2. Entries built for major 3 or earlier are rejected before
any module callback runs and must be rebuilt against the current core SDK.
Preparation, inference, `close()` and destruction run on the prepared device: core makes
it current for the call and returns with the calling thread's current CUDA device and
context unchanged, on success and on failure. A thread whose current device differs can
therefore run and release the model. Module callbacks for preparation, inference and
release must use the model context made current by core and must not call `cudaSetDevice`:
a module linked into the executable shares the caller's CUDA runtime device state.

`model.family_contract` exposes the same native family's Frame and parameter declarations.
Python contract construction uses the native C validation as well.

When both channel declarations are exact and neither contains `A`, core also accepts
the declared input sequence followed by one `A`: RGB accepts RGBA, and BGR accepts BGRA.
The module receives only its declared channels. Core appends the input alpha to the
module result, using bilinear resize when dimensions change and converting alpha to
the result's dtype, range and bit depth. The module's other pixels and color metadata
stay unchanged. Core applies no extra clamp, color/gamma conversion or premultiplication
to alpha. Integer representation conversion includes pixtreme's rounding and saturation;
float results retain values outside [0,1].
This rule is shared by normal and CUDA Graph inference; alpha does not enter auxiliary
inputs or temporal state. Family queries and model contracts retain the module's
declarations. All other input checks still apply, and other channel sequences and
families retain their declared behavior.

Architecture modules provide the core's descriptors and callbacks; the common core
adapter supplies Python model objects. Build modules against the core SDK and
pixtreme headers compatible with the pixtreme loaded by the process. Core requires
pixtreme 3.14.2 or later and checks its ABI compatibility at runtime. The core's
architecture table includes `spanv2` and `cda_vsr`; it does not recommend the older
`span` distribution.

## Creating a module by name from C and C++

C and C++ consumers can create a module's model from the module name and name/value
string options, without linking the module. The result is an ordinary model handle:
prepare, run, close and destroy it as above. Python uses
`pixtreme.infer.create_model(name, options)`.

```c
pixtreme_infer_option_t weights = PIXTREME_INFER_OPTION_INIT, precision = PIXTREME_INFER_OPTION_INIT;
weights.name = "weights"; weights.value = "/models/spanv2.safetensors";
precision.name = "precision"; precision.value = "fp16";
/* ... input_height, input_width, and optionally use_cuda_graph ... */
const pixtreme_infer_option_t *options[] = {&weights, &precision /* , ... */};
pixtreme_infer_model_t *model = NULL;
pixtreme_infer_error_t *error = NULL;
pixtreme_infer_status_t status = pixtreme_infer_model_create_by_name(
    "spanv2", options, sizeof options / sizeof options[0], &model, &error);
```

```cpp
auto model = pixtreme::infer::Model::create_by_name("spanv2", {
    {"weights", "/models/spanv2.safetensors"}, {"precision", "fp16"},
    {"input_height", "720"}, {"input_width", "1280"}, {"use_cuda_graph", "true"}});
```

A module name matches `[a-z][a-z0-9_]*` and equals the module's Python root
`pixtreme.infer.<name>`. Option values are strings: integers are decimal, booleans are
`true` or `false`, rationals are `<numerator>/<denominator>`, and a hierarchical name
separates its levels with `.`. Empty values are never integers, booleans or rationals;
whether an empty text value is acceptable is up to each module. Every module accepts the
common options `weights` (a nonempty path; relative paths resolve against the process
working directory), `precision` (`fp32`,
`fp16`, `int8` or `fp8`), `input_height`, `input_width` and `use_cuda_graph`
(default `false`). The module rejects unknown, duplicate and missing options and values
of the wrong type or range by option name; errors never contain option values.

The status tells the failures apart: `PIXTREME_INFER_INVALID_ARGUMENT` for a malformed
name or rejected options, `PIXTREME_INFER_MODULE_NOT_FOUND` when the module is not
installed (the message names the distribution to install for a published module),
`PIXTREME_INFER_MODULE_LOAD_FAILED` when its entry library exists but cannot be
loaded (the message carries the loader's reason), and `PIXTREME_INFER_INCOMPATIBLE_ABI`
when its entry is missing or was built for an incompatible core ABI. Creation can be
called from several threads, and each call returns an independent model. To replace a
running model, close and destroy the old model and create the new one.

Named creation and both queries share one resolver. An application that links module
implementations into its executable can supply their descriptors once, before any
named operation begins:

```cpp
pixtreme::infer::set_module_entries({pixtreme_infer_module_entry_my_architecture()});
auto family = pixtreme::infer::Family::query_by_name("my_architecture", {
    {"temporal", "true"}}); // module-specific settings that determine this family
```

In C, `pixtreme_infer_module_entries_set` accepts an array of descriptor pointers;
`pixtreme_infer_family_query_by_name` returns an owned family, released with
`pixtreme_infer_family_destroy`. The C++ `Family` owns the same handle. The family
outlives models and other queries, retains symbolic H/W dimensions, and can be read
before weights or input dimensions are known. Query does not create a model, allocate
GPU memory, initialize CUDA or create a context. It requires the settings that determine
the family; creation-only settings may be omitted, but supplied settings are still
validated. Query success does not promise that creation or preparation will succeed.
A module must provide query and model families from one declaration.

Core exposes fixed module settings through
`pixtreme_infer_option_definitions_query_by_name(name, &definitions, &error)`.
Read its borrowed descriptor with `pixtreme_infer_option_definitions_get_desc` and
release the owned result with `pixtreme_infer_option_definitions_destroy`.
C++ uses `OptionDefinitions::query_by_name(name)` and `desc()`; Python uses
`pixtreme.infer.query_option_definitions(name)`, returning an immutable tuple of
`OptionDefinition` values. A NULL descriptor (Python `None`) means no definition;
a non-NULL descriptor with zero items (Python `()`) is a defined empty table.
The callback `query_options` returns static storage without settings, allocation,
file access, backend (inference runtime SDK) initialization or CUDA work. The OS
loader loads the entry's shared-library dependencies just as it does for named
creation and family queries. Core copies the table into independent owned storage,
using the same resolver as creation and family queries. For an entry with a
compatible core ABI, a missing or NULL `query_options` callback makes only this
query return `INCOMPATIBLE_ABI`. Entries with a different ABI major are rejected
before any module callback runs.
Definitions include names/prefixes, types, units, required flags, fixed/derived/owner
default handling, bounds, enum values and descriptions. Modules use one declaration
for table-expressed creation rules. Modules also check conditions outside the table,
such as coupled settings and checkpoint contents: satisfying the table does not
guarantee creation. `verification.verify_option_definitions(name, valid_options)`
tries table-permitted inputs (included boundaries, enum values, both boolean values,
permitted empty strings, omission of settings with fixed defaults) and table-forbidden
inputs (missing required settings, forbidden empty strings and values outside
enums/bounds). Family-only required settings are checked by family query. Accepting a
table-forbidden input is a mismatch. Only an invalid-argument diagnostic identifying
the tested key proves the rejection of a table-forbidden input; rejecting a
table-permitted input leaves the item unverified, because the table alone cannot
identify the reason. Unrelated, unidentified, backend and ABI failures also leave the
item unverified. The meaning of fixed defaults remains unverified because these
operations cannot observe it.

List acceptance is atomic and ordered against the first named operation on every
thread, including a failed operation. Invalid descriptors, absent/invalid names and
duplicate names return `INVALID_ARGUMENT` with a distinct reason. A failed acceptance
can be corrected before any named operation starts. A second acceptance, or acceptance
after a named operation starts, returns `INVALID_STATE` and leaves the list unchanged.
An empty list counts as the one successful acceptance. A different ABI major rejects
the whole list with `INCOMPATIBLE_ABI` before its name or callbacks are read. For the
same major, a missing name is an acceptance error; a newer minor or missing creation
callback is recorded and reported when the name is used. Descriptor storage and names
remain immutable and alive until process exit; the array itself is borrowed only for
the call. Listed entries never fall back to a shared entry on ABI or callback failure.
Unlisted names use the shared-library path below. The static-core build and its lookup
behavior are implemented separately; this describes the shared core.

A module distribution makes itself available by name with one entry library:

- File: `pixtreme/infer/<name>/lib/libpixtreme_infer_<name>_entry.so` in the wheel. The
  core derives the path from the directory that contains its own `lib/` directory (the
  directory of `pixtreme/infer/lib/libpixtreme_infer.so.4`), without scanning
  directories, reading environment variables or reading registration files. The file name carries no module ABI version: the entry library
  depends on the module's own shared library (`NEEDED`, with RUNPATH `$ORIGIN`), so both
  the Python binding and creation by name use the same loaded module library.
- Entry function: the entry library exports
  `const pixtreme_infer_module_entry_t *pixtreme_infer_module_entry(void)` with C linkage.
  It returns a descriptor with static storage and does no CUDA, file or allocation work.
- ABI: the descriptor carries the core ABI the module was built against
  (`PIXTREME_INFER_MODULE_ENTRY_INIT` fills `PIXTREME_INFER_ABI_MAJOR` and `_MINOR`) and
  the module's creation function. The descriptor includes the module name and a
  `query_family` callback with the same options and an owned-family output. The core
  calls callbacks only when the majors are equal and the module's minor is not newer
  than the core's. For a compatible entry without `query_family`, creation remains
  available and family queries return `INCOMPATIBLE_ABI`. Linked implementations
  expose `pixtreme_infer_module_entry_<module>` with C linkage and return the same
  descriptor shape. The application cannot assign a different name to an entry.
- Lifetime: the core opens each name's entry library once per process and never closes
  it. Module state shared by instances must be thread-safe, and instances used on
  different threads must give the results each gives alone. A different module build
  takes effect in a new process.

Module callbacks for preparation, inference and release must use the model context made
current by core and must not call `cudaSetDevice`. With a statically linked CUDA runtime,
each runtime copy keeps its own device number for threads without a current context.
A module linked into the executable shares the caller's runtime copy, so `cudaSetDevice`
inside a callback changes the caller's device number.

Modules read their options with `pixtreme::infer::Settings` and
`pixtreme::infer::read_common_settings` from `<pixtreme/infer/core.hpp>`, which apply
these value forms and error rules in one place:

```cpp
pixtreme_infer_status_t create(const pixtreme_infer_option_t *const *options, uint64_t count,
                               pixtreme_infer_model_t **model, pixtreme_infer_error_t **error) {
    if (model) *model = nullptr;
    return pixtreme::infer::boundary(error, [&] {
        pixtreme::infer::Settings settings(options, count);
        auto common = pixtreme::infer::read_common_settings(settings);
        settings.finish(); // rejects every option no reader asked for
        *model = pixtreme::infer::make_model_handle<my_architecture::Implementation>(common);
    });
}
extern "C" __attribute__((visibility("default")))
const pixtreme_infer_module_entry_t *pixtreme_infer_module_entry(void) noexcept {
    // A creation-only entry remains compatible; append name and query_family
    // to support builtin selection and family queries.
    static const pixtreme_infer_module_entry_t entry = {
        sizeof(pixtreme_infer_module_entry_t), PIXTREME_INFER_ABI_MAJOR, PIXTREME_INFER_ABI_MINOR,
        create, nullptr, nullptr};
    return &entry;
}
```

The core's static table of published module names and distributions (`spanv2`,
`cda_vsr`) only guides installation; an unlisted name is created when its entry library
is installed. `pixtreme_infer_module_distribution` reads the table. Creation by name
works with the Linux and Windows wheel layouts; on Windows, see Windows Python usage.

## Architecture descriptors and Python models

An architecture module supplies its C descriptor and callbacks through
`<pixtreme/infer/module.h>` or `<pixtreme/infer/module.hpp>`. Python callers use
`pixtreme.infer.create_model(name, options)`, `query_family`, and
`query_option_definitions`. Core's common Python adapter constructs the typed
contracts and owns each native model through its low-level binding.

Extensions that expose other native operations use pixtreme's public
`<pixtreme/nanobind.h>` conversions for Frame, NDArray, Device, and Stream.
The core's public C++ `Model` and `make_model_handle` remain available to native
consumers and implementations.

`pixtreme::infer::Family::create(desc)` owns a standalone family and copies the input
declaration, strings, and arrays through the C interface. `Family` is move-only;
moving transfers ownership, and destruction or move assignment releases the previously
owned family. `Family::desc()` borrows its declaration and nested storage until that
family is destroyed or replaced. `pixtreme::infer::family_desc(model.contract().family)`
borrows a model's family declaration until the model is destroyed; closing the model
does not end that borrow. Never destroy a borrowed family. The common Python adapter copies borrowed
declarations into Python values while their owner is alive.

## Native CUDA Graphs and verification

The constructor's `use_cuda_graph` selects core's C++ graph implementation. Graph
preparation requires an explicit stream created with `cudaStreamNonBlocking`
(`px.cuda.stream_create(non_blocking=True)` in Python) and rejects other streams before
recording any graph, so work on the legacy default stream elsewhere does not disturb the
capture. Core orders graph capture against module preparation, `close()` and the
close performed by prepared destruction across all threads in the process. These
lifecycle calls may wait for another model's preparation or release; inference,
creation, named creation and queries continue without waiting for that ordering.
Module preparation and release may synchronize the CUDA context. Modules create and
release backend resources only during preparation, close and destruction. A module
callback must not wait for another thread calling core preparation, close or
destruction, and callers must not hold locks those callbacks need during lifecycle
calls. A callback can use another instance's lifecycle operations on the same thread.
While a model prepares, no thread may synchronize the whole device outside core's
lifecycle operations, because that invalidates the capture. Core does not order
captures or backend resource operations performed outside core. Core owns the fixed Frame and NDArray storage and borrows it to the module
through the IO view. The module owns backend history, supplies allocation-free backend
operations, and selects routes and temporal resets.
Core warms up and captures every route during preparation, restores initial state,
and releases partial resources if preparation fails. Preparation consumes no requests.

Core validates request structure before copying inputs, resetting state, or replaying.
Input/output copies stay outside capture. Returned Frames own independent pixels and
are not changed by later requests or model cleanup. Native input pixels may be released
after submission because pixtreme records their reads. The same rule applies to
auxiliary NDArrays allocated by pixtreme: core waits for recorded writers and records
its reads, so callers may release the arrays as soon as inference returns. For borrowed
or DLPack-imported arrays and Frames, callers keep the external memory owner alive
until the inference stream finishes reading it. Output writes are recorded on
the supplied stream. Use Frame `wait` before reading on another stream and
`record_stream` after its last queued use, or acquire through DLPack for its stream
handoff. Finish pending work before closing backend resources.

Graph outputs allocate their pixels on the inference stream passed to `prepare`.
Keep that stream alive until the last reference to every returned Frame, shallow
clone, and exported DLPack view has been released, including after the model is
closed. Prefer a stream created by `px.cuda.stream_create` and pass the Stream object,
as in the example above. Pixtreme retains this allocation
stream for the output pixels, so its Python object can be released earlier.
For an external stream, such as one created by CuPy, the caller must keep the
stream alive through those final references.

`pixtreme.infer.verification` remains Python. Supply `LifecycleContractCases` for
constructor allocations, contract equivalence before/after preparation, rejection
before preparation and after failure/close, and resource rollback after failed
preparation. `verify_module_contract` also checks Frame boundaries and temporal state.
`verify_cuda_graph_contract(CudaGraphContractSuite(...))` reuses those checks and compares
complete request sequences with independently prepared normal instances. Missing
observations remain unverified. Architecture modules own their fixtures, thresholds,
support declarations, and evidence.

Run the synthetic native GPU binding tests with
`uv run --no-sync python -m pytest -m gpu tests/test_native_binding.py` and select the
GPU through `CUDA_VISIBLE_DEVICES`.

## License

The core distribution `pixtreme-infer` is licensed under the MIT License; see
[LICENSE](LICENSE). The wheel also includes nanobind (BSD-3-Clause), robin-map (MIT),
nlohmann_json (MIT) with Hedley (CC0-1.0),
and a CUDA runtime license notice in `dist-info/licenses/`. Architecture distributions are separate distributions, each with its own
license. The core license does not apply to them, and installing one does not change the core
license.
