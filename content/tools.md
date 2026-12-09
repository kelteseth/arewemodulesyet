## Compilers

| Compiler     | C++20 Modules     | Info |
|--------------|-------------------|------|
| MSVC 2022    | ✅ (17.6)          |      |
| Clang        | ✅  (22)      |      |
| Apple Clang  | ❌                |      |
| GCC          | ✅  (15)      |      |

## Standard Libraries

| Standard Library | Provides `import std;` | Info |
|------------------|------------------------|------|
| MSSTL            | ✅ (17.10)             |      |
| libc++           | ✅ (18)           |      |
| libstdc++        | ✅ (15)       |      |

## Build Tools

| Tool          | C++20 Modules | `import std;` | Header Units | Info |
|---------------|---------------|---------------|--------------|------|
| Ninja         | ✅ 1.11       | ✅ 1.11       | ❌           |      |
| MSBuild       | ✅            | ✅            | ❌           |      |
| CMake         | ✅ 3.28       | ✅ 4.5        | ❌           | [Release](https://cmake.org/cmake/help/latest/release/4.5.html#languages) |
| XMake         | ✅            | ✅            | ✅           | [Release](https://github.com/xmake-io/xmake/wiki/Xmake-v2.7.1-Released,-Better-Cplusplus-Modules-Support) |
| Zork++        | ✅            | ✅            | ❌           | [Project](https://github.com/zerodaycode/Zork) |
| Build2        | ✅            | ✅ 0.17.0     | ❌           | [Issue Link](https://github.com/build2/build2/issues/333) |
| qbs           | ✅ 2.5        | ✅ 3.1        | ❌           | [Tutorial](https://qbs.io//docs/tutorial-10/) |
| Meson         | Partial       | ❌            | ❌           | [Issue Link](https://github.com/mesonbuild/meson/issues/5024) |
| Gnu Make      | ✅            | ❌            | ❌           | [Demo Project](https://github.com/fvilante/cpp20_modules_with_gcc_demo) |
| Bazel         | ✅            | ⚙️            | ❌           | [Issue Link](https://github.com/bazelbuild/bazel/issues/4005) |
| Gradle        | ❌            | ❌            | ❌           | [Issue Link](https://github.com/gradle/gradle/issues/29009) |
| Cabin         | ❌            | ❌            | ❌           | [Issue Link](https://github.com/cabinpkg/cabin/issues/1505)   |
| Zig           | ❌            | ❌            | ❌           | [Issue Link](https://github.com/ziglang/zig/issues/15496)     |
| HMake         | ✅            | ✅            | ✅           |      |
| GNU Autotools | ❌            | ❌            | ❌           |      |
| Scons         | ⚙️            | ❌            | ❌           | [PR for GCC support](https://github.com/SCons/scons/pull/4248) |
| ccache        | ⚙️            | ❌            | ❌           | [PR](https://github.com/ccache/ccache/pull/1523) |
| sccache (clang) | ✅          | ✅            | ❌           |      |
| sccache (gcc/MSVC) | ❌       | ❌            | ❌           |      |
| fastbuild     | ❌            | ❌            | ❌           | [Issue Link](https://github.com/fastbuild/fastbuild/issues/1026) |
| qmake         | ❌            | ❌            | ❌           | 💀 Deprecated and should no longer be used! |
| mcpp          | ✅            | ✅            | ❌           | [A module-first build tool written entirely in C++23 modules](https://github.com/mcpp-community/mcpp) |

## Language Server (IDE Support)

| Tool               | C++20 Modules | Info |
|--------------------|---------------|------|
| Clangd             | ✅  | [C++20 Modules in clangd](https://chuanqixu9.github.io/c++/2025/12/03/Clangd-support-for-Modules.en.html) |
| clice              | ✅  | [Named modules and cached module interfaces](https://github.com/clice-io/clice) |
| vscode-cmake-tools | ❌            | [Issue Link](https://github.com/microsoft/vscode-cmake-tools/issues/3335) |
| mcpp-language-server (mcppls) | ✅ | [C++20/23 Modules: GCC, Clang, MSVC & MinGW](https://github.com/Sunrisepeak/mcpp-language-server) |

## Static analyzers

| Tool          | C++20 Modules      | `import std;` | Header Units | Info |
|---------------|--------------------|---------------|--------------|------|
| Sonar         | Experimental       | ✅            | ❌          | [Modules documentation](https://docs.sonarsource.com/sonarqube-cloud/analyzing-source-code/languages/c-family/customizing-the-analysis#cpp-20-modules) | 

## Preprocessor

| Tool   | C++20 Modules | Info |
|--------|---------------|------|
| Qt moc | ⚙️ (6.12)      | **Update Sep 2026:** Qt 6.12 adds basic C++ modules support to moc. When moc'ing module interfaces and partitions, the generated cpp file is now made part of the respective module. `Q_OBJECT` & friends are still **not** supported in implementation units and private module fragments. There is still a lot of work to be done (tracked in [QTBUG-86697](https://bugreports.qt.io/browse/QTBUG-86697)), and most other Qt modules will likely need small fixes to work with modules as well. <br><br> As [abbapoh](https://www.reddit.com/user/abbapoh/) points out, modules have so far been tested with Qt Creator as a [proof of concept](https://codereview.qt-project.org/c/qt-creator/qt-creator/+/755635); there are currently no plans to add modules support to qtbase itself. The moc machinery has also been [back-ported to Qbs](https://codereview.qt-project.org/c/qbs/qbs/+/758007), so modules should work with older Qt versions when building with Qbs. The same could probably be done with CMake, although it requires knowing the includes in order to patch the generated file properly. <br><br> Background: the last mailing-list conversation happened mid December 2023 [here](https://lists.qt-project.org/pipermail/development/2023-December/044800.html), where fabiankosmale [laid out the challenges](https://lists.qt-project.org/pipermail/development/2023-December/044802.html). |
