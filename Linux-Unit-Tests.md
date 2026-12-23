The unit tests of the DwpReader library are in `Studio/DwpReader/test`. They run on Ubuntu 24.04, in the workflow described below.

<a href="https://github.com/magic-lantern-studio/mle-studio/actions/workflows/unit-tests-ubuntu-24.04.yml"><img src="https://github.com/magic-lantern-studio/mle-studio/actions/workflows/unit-tests-ubuntu-24.04.yml/badge.svg" alt="Unit Tests (Ubuntu 24.04)"></a>

The DwpReader is the Java Native Interface library that the Studio uses to read a Digital Workprint (see [Continuous Integration](Continuous-Integration) for how it is built). The tests load the library into a Java virtual machine and read workprints through the Studio's own `DwpReader` class.

## What is tested

The tests are JUnit 5 classes in `Studio/DwpReader/test/src`:

| Class | What it checks |
|---|---|
| `DwpReaderTest` | The three native methods: reading by file name and from bytes, the bytes written back, null and missing arguments, non-ASCII and very long file names, files that are missing, empty, unreadable or not workprints. |
| `DwpTableTest` | The table that the library builds: every item type and property type, nesting, tags, and arrays from none to 100,000 elements. |
| `DwpCorpusTest` | The sample workprints in `test/workprints`, read by file and from bytes, and compared with the output that the Digital Workprint library writes. |
| `DwpRobustnessTest` | Workprints that are cut off or are noise, includes that are missing or loop, reads from several threads, a workprint of 200,000 items, and memory use over 12,000 reads. |
| `StandInsTest` | The stand-ins described below, compared with the Studio's sources. |

The native code finds the Studio's Java classes by name, so the tests supply small stand-ins for them (in `test/standins`). This means that no Eclipse jars are needed. `StandInsTest` compares the constructors of the stand-ins with the real classes, so a change in the Studio is noticed.

Each test method of `DwpReaderTest` runs in its own Java virtual machine, so that a crash fails only that test, and every test also runs a second time with `-Xcheck:jni`. A JNI error or warning fails the test. The two heaviest tests, of many items and many reads, run without `-Xcheck:jni` because it makes them too slow.

## The workflow

The workflow [unit-tests-ubuntu-24.04.yml](https://github.com/magic-lantern-studio/mle-studio/blob/master/.github/workflows/unit-tests-ubuntu-24.04.yml) runs after each successful run of the Continuous Integration Build (Ubuntu 24.04) on `master`, for the same commit. It can also be started manually from the Actions page ("Run workflow"), and then it uses the latest successful build. It runs for Release and Debug, with Java 17:

1. It downloads the artifact `mle-studio-ubuntu-24.04-<type>` of that build into `$MLE_ROOT`.
2. It builds the tests with CMake. CMake builds the DwpReader library again and downloads JUnit from Maven Central, trying three addresses and checking the SHA-256 of the file.
3. It runs the tests with `ctest`.

## Running the tests on your own system

You need a JDK 17 or later, CMake, and the Digital Workprint, math and utility libraries installed in `$MLE_ROOT` (see [CMake Build Instructions for Linux](CMake-Build-Instructions-for-Linux)). From the top of your mle-studio checkout:

```
export JAVA_HOME=/path/to/jdk
export MLE_ROOT=/path/to/MagicLantern
cmake -S Studio/DwpReader/test -B build/DwpReader-test -DCMAKE_BUILD_TYPE=Release
cmake --build build/DwpReader-test
ctest --test-dir build/DwpReader-test --output-on-failure
```

To use a copy of the JUnit console jar that you already have, add `-DDWPREADER_JUNIT_JAR=/path/to/junit-platform-console-standalone.jar`. Use `-DCMAKE_BUILD_TYPE=Debug` to test the Debug library, and `ctest -R <name>` to run some of the tests.

## More information

The test plan, with the findings from writing the tests and the phases of the work, is the Word document [mle-studio-DwpReader-Test-Plan.docx](https://github.com/magic-lantern-studio/mle-studio/blob/master/Studio/DwpReader/test/doc/mle-studio-DwpReader-Test-Plan.docx). The tests do not run on Windows yet.
