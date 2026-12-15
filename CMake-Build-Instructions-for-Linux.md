This page describes how to build and install the DwpReader library (`libDwpReader`) on Linux using CMake. DwpReader is the Java Native Interface library that the Magic Lantern Studio plugins use to read a Digital Workprint. The project is in `Studio/DwpReader/linux/DwpReader`, and it installs the same header and shared library as the autotools build there.

It is the only part of mle-studio with a CMake build. The Windows build uses a Visual Studio solution.

## Prerequisites

### Magic Lantern core

`libDwpReader` is linked with the DWP, math and utility libraries. Build and install them into `$MLE_ROOT` first, in this order:

1. [`mle-core-util`](https://github.com/magic-lantern-studio/mle-core-util/wiki/CMake-Build-Instructions)
2. [`mle-core-math`](https://github.com/magic-lantern-studio/mle-core-math/wiki/CMake-Build-Instructions)
3. [`mle-core-dwp`](https://github.com/magic-lantern-studio/mle-core-dwp/wiki/CMake-Build-Instructions)

Use the same build type as for DwpReader: a Debug build needs the Debug libraries (`libdwpd`, `libmlmathd` and `libmlutild`).

### Tools and packages (Ubuntu 24.04)

CMake 3.13 or later, a C++17 compiler and a Java Development Kit (JDK):

```bash
sudo apt-get update
sudo apt-get install -y build-essential cmake openjdk-17-jdk
```

### Environment

| Variable | Meaning |
|----------|---------|
| `MLE_ROOT` | The Magic Lantern installation directory. If it is not set, the build uses `/opt/MagicLantern`. |
| `JAVA_HOME` | The JDK whose JNI headers are used. |
| `MLE_HOME` | The top of your mle-studio checkout. Only needed for [`install_plugin`](#installing-into-the-studio-plugin). |

```bash
export MLE_ROOT=/opt/MagicLantern
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64
```

## Building

```bash
git clone https://github.com/magic-lantern-studio/mle-studio.git
cd mle-studio/Studio/DwpReader/linux/DwpReader
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
cmake --install build
```

You need write access to `$MLE_ROOT` to install. The library is installed under `$MLE_ROOT` unless you give another location with `-DCMAKE_INSTALL_PREFIX`; the dependencies are always taken from `$MLE_ROOT`.

The compiler warns that `CDwpJNIRegistry.cpp` converts string constants to `char*`. The warnings do not stop the build.

### Debug builds

Use `-DCMAKE_BUILD_TYPE=Debug` and a separate build directory, such as `-B build-debug`. A Debug build defines `MLE_DEBUG`, disables optimization, and adds a `d` suffix to the library name (`libDwpReaderd.so`), as the other Magic Lantern CMake builds do. Release and Debug can be installed side by side.

## What gets installed

All paths are relative to `$MLE_ROOT`.

| File | Location |
|------|----------|
| `libDwpReader.so.1.0.0` (with `libDwpReader.so.1` and `libDwpReader.so` links) | `lib` |
| `com_wizzer_mle_studio_dwp_DwpReader.h` | `include` |

The installed library records where the Magic Lantern libraries are, so `LD_LIBRARY_PATH` does not need to be set for them.

## Installing into the Studio plugin

The `install_plugin` target copies the library into the Studio plugin, under `$MLE_HOME`:

```bash
export MLE_HOME=/path/to/mle-studio
cmake -S . -B build
cmake --build build --target install_plugin
```

The copy is `Studio/plugins/com.wizzer.mle.studio.dwp.reader.linux/os/linux/x86_64/libDwpReader.so`. It has that name for a Debug build too, because Java loads the library as `DwpReader`.

The location of the plugin is read when CMake configures the build, so configure again after changing `MLE_HOME`.

## Uninstalling

The `uninstall` target removes the files listed in `install_manifest.txt`. It does not remove the copy in the Studio plugin.

```bash
cmake --build build --target uninstall
```

## Continuous integration

The GitHub Actions workflow for Ubuntu 24.04 builds DwpReader on every push to `master`. See [Continuous Integration](Continuous-Integration).

## Troubleshooting

| Message | Cause and fix |
|---------|---------------|
| `Could NOT find JNI` | No JDK was found. Install one and set `JAVA_HOME`, then delete the build directory and configure again. |
| `Could not find libdwp in .../lib`, `libmlmath` or `libmlutil` (with a `d` suffix for Debug) | `mle-core-dwp`, `mle-core-math` or `mle-core-util` is not installed in `$MLE_ROOT` for this build type. Install it first. |
