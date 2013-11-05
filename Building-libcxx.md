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

Release:
```bash
> (cd _builds/ && rm -rf && cmake -DCMAKE_TOOLCHAIN_FILE=${POLLY_ROOT}/CustomLibcxx.cmake -DLIBCXX_ENABLE_SHARED=OFF -DLIBCXX_ENABLE_ASSERTIONS=OFF -DCMAKE_BUILD_TYPE=Release .. && make VERBOSE=1 install)
...
/usr/bin/c++ ... -O3 -DNDEBUG ...
...
> ls _install/custom_libcxx/lib/libc++.a
_install/custom_libcxx/lib/libc++.a
```

### Build example
```bash
> cd ${POLLY_ROOT}/examples/00-link-custom-libcxx
> mkdir _builds/make-debug
> (cd _builds/make-debug && rm -rf * && cmake -DCMAKE_TOOLCHAIN_FILE=${POLLY_ROOT}/CustomLibcxx.cmake -DCMAKE_BUILD_TYPE=Debug -DLibcxx_USE_STATIC_LIBS=ON ../.. && make VERBOSE=1)
```
```bash
> (cd _builds/ && rm -rf * && cmake -DCMAKE_BUILD_TYPE=Debug -DCMAKE_TOOLCHAIN_FILE=${POLLY_ROOT}/CustomLibcxx.cmake -DLibcxx_USE_STATIC_LIBS=ON .. && make VERBOSE=1)
/usr/bin/c++ ... /.../llvm/libcxx/_install/custom_libcxx/lib/libc++d.a /usr/lib/libc++abi.dylib
```

```bash
/usr/bin/c++ ... /.../llvm/libcxx/_install/custom_libcxx/lib/libc++d.a /usr/lib/libc++abi.dylib
```

```bash
> (cd _builds/ && rm -rf * && cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_TOOLCHAIN_FILE=${POLLY_ROOT}/CustomLibcxx.cmake -DLibcxx_USE_STATIC_LIBS=ON .. && make VERBOSE=1)
```

```bash
/usr/bin/c++ ... /.../llvm/libcxx/_install/custom_libcxx/lib/libc++.a /usr/lib/libc++abi.dylib
```