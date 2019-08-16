CPM differs from conventional package managers as it supports adding any type of project from any source without any modifications to the original code base. However, this means that all information required to download and configure the project must be provided by project users, as illustrated in the examples. To make this as convenient as possible, please see the following guidelines:

1. Use [CMake](https://cmake.org/) to build your project.
2. Use _Modern_ CMake features like targets and properties. See [here](https://pabloariasal.github.io/2018/02/19/its-time-to-do-cmake-right/) and [here](https://rix0r.nl/blog/2015/08/13/cmake-guide/).
3. Provide an [interface target](https://cmake.org/cmake/help/latest/command/target_include_directories.html) if you provide public includes.
4. Understand semantic versioning [here](https://semver.org/spec/v2.0.0.html) and [here](https://en.wikipedia.org/wiki/Software_versioning).
5. Use the version in your project e.g. `project("myproj" VERSION 0.1.0.0 LANGUAGES CXX)`.
6. Tag your releases with the version.
7. Provide options to enable or disable tests and examples.