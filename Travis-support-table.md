* https://github.com/travis-ci-tester/toolchain-table

### Mac OS X (TODO)
  name             | support | notes
-------------------|---------|------
  default          | **YES** |
  libcxx           | **YES** |
  clang_libstdcxx  | **YES** |
  custom_libcxx    | *no*    | Libcxx installation needed (TODO hunter?)
  xcode            | **YES** |
  gcc              | **YES** |
  gcc48            | *no*    | This is linux workaround toolchain
  ios              | *no*    | need to install developer sertificate (use `ios-nocodesign`)
  ios-i386-armv7   | *no*    | need to install developer sertificate (use `ios-nocodesign`)
  ios-nocodesign   | **YES** |
  analyze          | **YES** |
  sanitize_address | *no*    | https://github.com/travis-ci-tester/travis-test-mac-clang-address-sanitizer (Need to build clang from sources)
  sanitize_leak    | *no*    | [linux only](http://clang.llvm.org/docs/LeakSanitizer.html)
  sanitize_memory  | *no*    | [linux only](http://clang.llvm.org/docs/MemorySanitizer.html)
  sanitize_thread  | *no*    | [linux only](http://clang.llvm.org/docs/ThreadSanitizer.html)

### Linux

  name             | support | notes
-------------------|---------|------
  default          | **YES** |
  libcxx           | *no*    | https://github.com/travis-ci-tester/travis-test-clang-with-libcxx
  clang_libstdcxx  | **YES** |
  custom_libcxx    | *no*    | Libcxx installation needed (TODO hunter?)
  xcode            | *no*    | Mac OS X only
  gcc              | *no* | https://github.com/travis-ci-tester/travis-test-gcc-cxx-11
  gcc48            | **YES** | workaround for broken `gcc`
  ios              | *no*    | Mac OS X only
  ios-i386-armv7   | *no*    | Mac OS X only
  ios-nocodesign   | *no*    | Mac OS X only
  analyze          | **YES** |
  sanitize_address | **YES** |
  sanitize_leak    | **YES** |
  sanitize_memory  | *no* | https://github.com/travis-ci-tester/travis-test-linux-clang-memory-sanitizer
  sanitize_thread  | **YES** |