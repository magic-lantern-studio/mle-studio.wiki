The DwpReader is the library that the Magic Lantern Studio uses to read a Digital Workprint and exposes the items to Java applications and tools. This page describes what it is for, and the Digital Workprint Viewer, a standalone tool that is built on it.

# Overview

A Digital Workprint (`.dwp`) is the text file that describes a title: its stages, sets, scenes, groups, actors, roles, properties and media references. The Studio tools work on a workprint as a tree of items, and the DwpReader turns the text of a workprint into that tree.

The DwpReader is a Java Native Interface (JNI) library. The parsing is done in C++, by the Digital Workprint library, and the result is handed to Java as a table of objects:

* `libDwpReader` (and `libDwpReaderd`, the Debug build) is the native library, in `Studio/DwpReader`.
* `com.wizzer.mle.studio.dwp.DwpReader` is the Java class, in `Studio/plugins/com.wizzer.mle.studio.dwp`.

The native code builds the table by creating the Studio's own Java classes by name: a `DwpTable`, and one of the 36 `Dwp...Attribute` classes for each item of the workprint. The classes must therefore be on the class path of the program that uses the library.

## Using it from Java

```java
System.loadLibrary("DwpReader");     // the class does not load the library itself

DwpReader reader = new DwpReader("title.dwp");    // or new DwpReader(byte[])
DwpTable table = reader.read();      // null if the workprint cannot be read
```

* `DwpReader(String)` reads a file, and `DwpReader(byte[])` reads the contents of a workprint that is already in memory.
* `read()` returns the table of the items in the workprint, or `null` if it cannot be read.
* Reading a file follows the `Include` items of the workprint. Reading bytes does not read the files that are included.
* The class does not load the library, so the program calls `System.loadLibrary("DwpReader")` first, and the library must be on `java.library.path`.

The Eclipse-based Studio uses it this way. The tests and the viewer below use it without Eclipse.

## Building and testing the library

The library is built with CMake (see [CMake Build Instructions for Linux](CMake-Build-Instructions-for-Linux)) and by the Visual Studio project in `Studio/DwpReader/win32`. Both are built by [Continuous Integration](Continuous-Integration), and its tests are described in [Unit Tests](Unit-Tests).

# Digital Workprint Viewer

The Digital Workprint Viewer is a Swing tool that reads a workprint with the DwpReader and shows it. It is in `Studio/DwpReader/java`, and it needs no Eclipse: the classes that the native code creates for the table are small stand-ins that are part of the tool, in `model`.

The workprint is in a tree of its items on the left, and in a text editor on the right.

## Features

* **Tree of the workprint.** Every item of the workprint is a node: stages, sets, scenes, groups, actors, properties, media references and the rest, nested as they are in the file. The labels show the keyword and arguments of the item, without its tags.
* **Text editor.** The workprint is in ASCII, as it is in the file, with its tags. The text is not changed by opening it. You can edit it, and the tree is read again a moment after you stop typing.
* **Tree selection scrolls the text.** Selecting an item in the tree highlights the item in the text and scrolls it to the top.
* **File menu.** Open, Save, Save As, Close and Exit. The file is saved as it was read (a file with Windows line endings keeps them), and the tool asks before it discards changes. Close closes the workprint; closing the window exits.
* **Find and Find and Replace.** Each is a dialog on the Edit menu. Find Next selects the match in the text and selects the item that contains it in the tree.
* **Filter on Tag.** The Edit menu asks for a tag, with the tags of the workprint to choose from, and limits the tree to the items that have that tag, with everything inside them and the items that lead to them. The text still shows the whole workprint. Leave the tag empty to show every item again.
* **Status panel.** At the bottom of the window: the number of items, and while a filter is on, the tag and how many items are shown, for example `Filter on tag win32: 13 of 58 items shown`.
* **About.** The Wizzer Works copyright.

## Build

You need a JDK 17 or later, CMake, and the Digital Workprint, math and utility libraries installed in `$MLE_ROOT` (see [CMake Build Instructions for Linux](CMake-Build-Instructions-for-Linux)). From the top of your mle-studio checkout:

```
export JAVA_HOME=/path/to/jdk
export MLE_ROOT=/path/to/MagicLantern
cd Studio/DwpReader/java
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

This builds `libDwpReader` as well as the tool. The result is `build/DwpViewer.jar`, with the library in `build/lib`.

## Run

```
cmake --build build --target run
```

To open a workprint when the tool starts, configure with `-DDWP_FILE=<file>`. To run without CMake, put `build/lib` on the library path:

```
java --enable-native-access=ALL-UNNAMED -Djava.library.path=build/lib -jar build/DwpViewer.jar [file]
```

The file is optional; use File, Open to choose one.

## Notes

* The tree is built from the text, so the files named by `Include` items are not read into the tree.
* `DwpReader` reports workprint errors, such as an include that cannot be opened, on the console, not in the window.
* The tool has been run on Linux. It is not built by the Continuous Integration workflows, and it has no tests of its own yet.
