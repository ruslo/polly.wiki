* https://github.com/travis-ci-tester/toolchain-table

### Mac OS X
  name             | support | notes
-------------------|---------|------
  default          | **YES** |
  libcxx           | **YES** |
  clang-libstdcxx  | **YES** |
  custom-libcxx    | *no*    | Libcxx installation needed (TODO hunter?)
  xcode            | **YES** |
  gcc              | **YES** |
  gcc48            | *no*    | This is linux workaround toolchain
  ios              | *no*    | need to install developer sertificate (use `ios-nocodesign`)
  ios-i386-armv7   | *no*    | need to install developer sertificate (use `ios-nocodesign`)
  ios-nocodesign   | **YES** |
  analyze          | **YES** |
  sanitize-address | *no*    | https://github.com/travis-ci-tester/travis-test-mac-clang-address-sanitizer (Need to build clang from sources)
  sanitize-leak    | *no*    | [linux only](http://clang.llvm.org/docs/LeakSanitizer.html)
  sanitize-memory  | *no*    | [linux only](http://clang.llvm.org/docs/MemorySanitizer.html)
  sanitize-thread  | *no*    | [linux only](http://clang.llvm.org/docs/ThreadSanitizer.html)

### Linux

  name             | support | notes
-------------------|---------|------
  default          | **YES** |
  libcxx           | *no*    | https://github.com/travis-ci-tester/travis-test-clang-with-libcxx
  clang-libstdcxx  | **YES** |
  custom-libcxx    | *no*    | Libcxx installation needed (TODO hunter?)
  xcode            | *no*    | Mac OS X only
  gcc              | *no* | https://github.com/travis-ci-tester/travis-test-gcc-cxx-11
  gcc48            | **YES** | workaround for broken `gcc`
  ios              | *no*    | Mac OS X only
  ios-i386-armv7   | *no*    | Mac OS X only
  ios-nocodesign   | *no*    | Mac OS X only
  analyze          | **YES** |
  sanitize-address | **YES** |
  sanitize-leak    | **YES** |
  sanitize-memory  | *no* | https://github.com/travis-ci-tester/travis-test-linux-clang-memory-sanitizer
  sanitize-thread  | **YES** |