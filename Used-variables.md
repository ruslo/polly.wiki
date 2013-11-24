### POLLY_TOOLCHAIN_NAME
Name of a toolchain that is used.
### POLLY_TOOLCHAIN_TAG
Install directory tag.
### CUSTOM_LIBCXX_LIBRARY_LOCATION
Setted by `CustomLibcxx.cmake` toolchain. If this variable is `TRUE`, you need to find libcxx yourself:
```cmake
if(CUSTOM_LIBCXX_LIBRARY_LOCATION)
  find_package(Libcxx REQUIRED)
  include_directories(${Libcxx_INCLUDE_DIRS})
  target_link_libraries(mytarget ${Libcxx_LIBRARIES})
endif()
```