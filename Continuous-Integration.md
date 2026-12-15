GitHub Actions is used to perform continuous integration for the mle-studio project.

See https://github.com/magic-lantern-studio/mle-studio/actions.

The workflows build the DwpReader library, the Java Native Interface library that the Magic Lantern Studio plugins use to read a Digital Workprint. The other components of mle-studio are not built.

A third workflow, [Unit Tests (Ubuntu 24.04)](#unit-tests-ubuntu-2404), runs the unit tests of the library after the Ubuntu build.

## Continuous Integration Build (Ubuntu 24.04)

<a href="https://github.com/magic-lantern-studio/mle-studio/actions/workflows/continuous-integration-ubuntu-24.04.yml"><img src="https://github.com/magic-lantern-studio/mle-studio/actions/workflows/continuous-integration-ubuntu-24.04.yml/badge.svg" alt="Build (Ubuntu 24.04)"></a>

The workflow [continuous-integration-ubuntu-24.04.yml](https://github.com/magic-lantern-studio/mle-studio/blob/master/.github/workflows/continuous-integration-ubuntu-24.04.yml) runs on every push to `master`, and can also be started manually from the Actions page ("Run workflow"). It builds the Release and Debug configurations with Java 17:

1. It downloads the latest `mle-core-dwp-ubuntu-24.04-<type>` artifact into `$MLE_ROOT`. The artifact contains the DWP, math and utility libraries and headers.
2. It builds and installs the DwpReader library (`libDwpReader`, or `libDwpReaderd` for Debug) with CMake, from `Studio/DwpReader/linux/DwpReader`.
3. It uploads the contents of `$MLE_ROOT` as the artifact `mle-studio-ubuntu-24.04-<type>`.

`<type>` is `Release` or `Debug`.

To build on your own system, set `JAVA_HOME` to a JDK, set `MLE_ROOT` to where the DWP, math and utility libraries are installed, and run these commands in `Studio/DwpReader/linux/DwpReader`:

```
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
cmake --install build
```

The library is installed into `$MLE_ROOT/lib`. To copy it into the Studio plugin as well, set `MLE_HOME` to the top of your mle-studio checkout and run `cmake --build build --target install_plugin`.

## Continuous Integration Build (Windows, Visual Studio 2022)

<a href="https://github.com/magic-lantern-studio/mle-studio/actions/workflows/continuous-integration-windows-msvc17.yml"><img src="https://github.com/magic-lantern-studio/mle-studio/actions/workflows/continuous-integration-windows-msvc17.yml/badge.svg" alt="Build (Windows, Visual Studio 2022)"></a>

The workflow [continuous-integration-windows-msvc17.yml](https://github.com/magic-lantern-studio/mle-studio/blob/master/.github/workflows/continuous-integration-windows-msvc17.yml) runs on every push to `master`, and can also be started manually. It builds the Release x64 configuration only, with Java 17, because the upstream artifact has only Release libraries:

1. It downloads the latest `mle-core-dwp-windows-Release` artifact into `%MLE_ROOT%`.
2. It builds the solution `Studio\DwpReader\win32\build\msvc17\JavaDwp.sln` with msbuild, which installs `DwpReader.dll` into `%MLE_ROOT%\bin64`.
3. It uploads the contents of `%MLE_ROOT%` as the artifact `mle-studio-windows-Release`.

To build on your own system, set `JAVA_HOME` and `MLE_ROOT` in the same way and build the solution with Visual Studio 2022. If `MLE_HOME` is set, the build also copies `DwpReader.dll` into the Studio plugin.

## Unit Tests (Ubuntu 24.04)

<a href="https://github.com/magic-lantern-studio/mle-studio/actions/workflows/unit-tests-ubuntu-24.04.yml"><img src="https://github.com/magic-lantern-studio/mle-studio/actions/workflows/unit-tests-ubuntu-24.04.yml/badge.svg" alt="Unit Tests (Ubuntu 24.04)"></a>

The workflow [unit-tests-ubuntu-24.04.yml](https://github.com/magic-lantern-studio/mle-studio/blob/master/.github/workflows/unit-tests-ubuntu-24.04.yml) runs after each successful Continuous Integration Build (Ubuntu 24.04) on `master`, for the Release and Debug configurations. It downloads the artifact of that build, builds the DwpReader tests and runs them with `ctest`. See [Unit Tests](Unit-Tests) for what is tested and how to run the tests yourself.
