CPM.cmake differs from conventional package managers as it supports adding any type of project from any source without any modifications to the original code base. However, this means that all information required to download and configure the project must be provided by project users, as illustrated in the examples. To make this as convenient as possible, please see the following guidelines:

1. Use [CMake](https://cmake.org/) to build your project.
2. Structure your project. See [Here](https://cliutils.gitlab.io/modern-cmake/chapters/basics/structure.html).
3. Use _modern_ CMake features like targets and properties. See [here](https://pabloariasal.github.io/2018/02/19/its-time-to-do-cmake-right/) and [here](https://rix0r.nl/blog/2015/08/13/cmake-guide/).
4. Understand semantic versioning [here](https://semver.org/spec/v2.0.0.html) and [here](https://en.wikipedia.org/wiki/Software_versioning).
5. Tag your releases with the version prefixed by a `v`.
6. Use the same version for the installed target for compatibility between local and global installations.
7. Don't include tests or other projects from the main CMakeLists.
8. Add your libraries dependencies using `CPMAddPackage` (for deterministic builds) or `CPMFindPackage` (will use global installs, if available).
9. Scope any options your root `CMakeLists.txt` depends on (e.g. `BUILD_TESTING` -> `MY_LIBRARY_BUILD_TESTING`) 

For a minimal example, see the [ModernCppStarter](https://github.com/TheLartians/ModernCppStarter).