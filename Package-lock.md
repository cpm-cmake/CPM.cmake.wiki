The package lock makes it easier to manage and override transitive dependencies. When using a package lock file, dependencies can be updated without modifying the main or other project's `CMakeLists.txt`. The package lock file should be added to version control.

## Usage

After including CPM.cmake, call `CPMUsePackageLock(package-lock.cmake)` to include `package-lock.cmake`, if it exists. This file can be created and updated using the target `cpm-update-package-lock`. Note that it should be added to version control.

## Example

The following lines should be added before declaring dependencies in the main `CMakeLists.txt`.

```cmake
include(cmake/CPM.cmake)
CPMUsePackageLock(package-lock.cmake)
```

To generate and update the package lock file, run the `cpm-update-package-lock` target.

```bash
cmake -H. -Bbuild
cmake --build build --target cpm-update-package-lock
```

All CPM.cmake dependencies will now be managed inside the package lock file.