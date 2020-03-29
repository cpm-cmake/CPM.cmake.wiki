As outlined in the README, there is more than one way to include `CPM.cmake` in your project. In addition to using the command line, you can add CMake code to auto download a specific release of `CPM.cmake` to your project an include it automatically.

````cmake
set(CPM_DOWNLOAD_LOCATION "${CMAKE_BINARY_DIR}/cmake/CPM.cmake")
set(CPM_VERSION 0.17.2)

if(NOT EXISTS ${CPM_DOWNLOAD_LOCATION})
  message(STATUS "Downloading CPM.cmake")
  file(DOWNLOAD https://github.com/TheLartians/CPM.cmake/releases/download/v${CPM_VERSION}/CPM.cmake ${CPM_DOWNLOAD_LOCATION})
endif(NOT EXISTS ${CPM_DOWNLOAD_LOCATION})

include(${CPM_DOWNLOAD_LOCATION})
````
To update the version of CPM that is included, just update the `CPM_VERSION` variable with the correct version *number*, omitting the `v` prefix.