Download `libcxx`, `polly` and `sugar` sources (can be done in one step using [gitenv](https://github.com/ruslo/gitenv)):
```bash
> git clone https://github.com/ruslo/gitenv
> cd gitenv
> git submodule update --init llvm/libcxx polly sugar
# update submodules
> git submodule foreach 'git checkout master && git pull'
# remember polly directory to reduce some typing job
> export POLLY_ROOT=`pwd`/polly
# example use this environment variable
> export SUGAR_ROOT=`pwd`/sugar
# build libcxx
> cd llvm/libcxx
> mkdir _builds
```
Now `CustomLibcxx.cmake` toolchain can be used. Note that all needed flags actually setted inside libcxx `CMakeLists.txt` file and only `CMAKE_INSTALL_PREFIX` really usefull here.
Building debug static version:
```bash
> (cd _builds/ && rm -rf * && cmake -DCMAKE_TOOLCHAIN_FILE=${POLLY_ROOT}/CustomLibcxx.cmake -DLIBCXX_ENABLE_SHARED=OFF -DCMAKE_BUILD_TYPE=Debug .. && make VERBOSE=1 install)
...
/usr/bin/c++ ... -D_DEBUG -D_LIBCPP_BUILD_STATIC ...
...
> ls _install/custom_libcxx/lib/libc++d.a 
_install/custom_libcxx/lib/libc++d.a
```

Release (**new flag**: -DLIBCXX_ENABLE_ASSERTIONS=OFF):
```bash
> (cd _builds/ && rm -rf && cmake -DCMAKE_TOOLCHAIN_FILE=${POLLY_ROOT}/CustomLibcxx.cmake -DLIBCXX_ENABLE_SHARED=OFF -DLIBCXX_ENABLE_ASSERTIONS=OFF -DCMAKE_BUILD_TYPE=Release .. && make VERBOSE=1 install)
...
/usr/bin/c++ ... -O3 -DNDEBUG ...
...
> ls _install/custom_libcxx/lib/libc++.a
_install/custom_libcxx/lib/libc++.a
```

### Build example
`CustomLibcxx.cmake` toolchain file can be used with `CMAKE_BUILD_TYPE` to link target to custom debug `libcxx`: 
```bash
> cd ${POLLY_ROOT}/examples/00-link-custom-libcxx
> mkdir -p _builds/make-debug
> (cd _builds/make-debug && rm -rf * && cmake -DCMAKE_TOOLCHAIN_FILE=${POLLY_ROOT}/CustomLibcxx.cmake -DCMAKE_BUILD_TYPE=Debug -DLibcxx_USE_STATIC_LIBS=ON ../.. && make VERBOSE=1)
/usr/bin/c++ ... /.../llvm/libcxx/_install/custom_libcxx/lib/libc++d.a /usr/lib/libc++abi.dylib
```

Same with release:
```bash
> cd ${POLLY_ROOT}/examples/00-link-custom-libcxx
> mkdir -p _builds/make-release
> (cd _builds/make-release && rm -rf * && cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_TOOLCHAIN_FILE=${POLLY_ROOT}/CustomLibcxx.cmake -DLibcxx_USE_STATIC_LIBS=ON ../.. && make VERBOSE=1)
/usr/bin/c++ ... /.../llvm/libcxx/_install/custom_libcxx/lib/libc++.a /usr/lib/libc++abi.dylib
```

`Default.cmake` toolchain file can be used to link to standard `libcxx` library:
```bash
> cd ${POLLY_ROOT}/examples/00-link-custom-libcxx
> mkdir -p _builds/make-default
> (cd _builds/make-default && rm -rf * && cmake -DCMAKE_TOOLCHAIN_FILE=${POLLY_ROOT}/Default.cmake ../.. && make VERBOSE=1)
/usr/bin/c++ -Wl,-search_paths_first -Wl,-headerpad_max_install_names CMakeFiles/simple_bin.dir/main.cpp.o -o simple_bin
```

**Note that**:
* `Libcxx_LIBRARIES` variable hold two version of library: debug(libc++d.a) and release(libc++.a). If `target_link_libraries` cmake function is used to link, corresponding version will be automatically selected.
`Libcxx_LIBRARY_DEBUG` and `Libcxx_LIBRARY_RELEASE` variables can be used to link library explicitly.
* `Libcxx_LIBRARIES` variable hold two libraries: `libc++` and `libc++abi`. `Libcxx_LIBRARY` and `LibcxxAbi_LIBRARY` variables can be used to link libraries explicitly.
* `Libcxx_USE_STATIC_LIBS` can be used to choose shared or static version (similar to [Boost_USE_STATIC_LIBS][1])
* path to custom `libcxx` found automatically by loading [gitenv/paths.cmake][2] file. Otherwise `LIBCXX_ROOT` variable need to be setted manually.

[1]: http://www.cmake.org/cmake/help/v2.8.12/cmake.html#module:FindBoost
[2]: https://github.com/ruslo/gitenv/blob/master/gitenv/paths.cmake