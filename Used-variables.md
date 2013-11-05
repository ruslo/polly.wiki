### POLLY_TOOLCHAIN_NAME
Name of a toolchain that is used.
### POLLY_TOOLCHAIN_PREFIX
Install directory prefix. Example: if `POLLY_TOOLCHAIN_PREFIX` is `mytoolchain`, directory will be `_install/mytoolchain`
### POLLY_INSTALL_PREFIX
Equal to `_install/${POLLY_TOOLCHAIN_PREFIX}`. Note that `CMAKE_INSTALL_PREFIX` will be `${PROJECT_SOURCE_DIR}/${POLLY_INSTALL_PREFIX}`
### CUSTOM_LIBCXX_LIBRARY_LOCATION
Setted by `CustomLibcxx.cmake` toolchain. If this variable is `TRUE`, you need to find libcxx yourself:
```cmake
if(CUSTOM_LIBCXX_LIBRARY_LOCATION)
  find_package(Libcxx REQUIRED)
  include_directories(${Libcxx_INCLUDE_DIRS})
  target_link_libraries(mytarget ${Libcxx_LIBRARIES})
endif()
```