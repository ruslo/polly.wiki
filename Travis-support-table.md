* https://github.com/travis-ci-tester/toolchain-table

### Mac OS X
  name             | support | notes
-------------------|---------|------
  default          | **YES** |
  libcxx           | **YES** |
  clang_libstdcxx  |         |
  custom_libcxx    | |
  xcode            | |
  gcc              | |
  gcc48            | |
  ios              | *no*    | need to install developer sertificate (use `ios-nocodesign`)
  ios-i386-armv7   | *no*    | need to install developer sertificate (use `ios-nocodesign`)
  ios-nocodesign   | **YES** |
  analyze          | |
  sanitize_address | |
  sanitize_leak    | |
  sanitize_memory  | |
  sanitize_thread  | |

### Linux

  name             | support | notes
-------------------|---------|------
  default          | **YES** |
  libcxx           | **YES** |
  clang_libstdcxx  |         |
  custom_libcxx    | |
  xcode            | *no*    | Mac OS X only
  gcc              | |
  gcc48            | |
  ios              | *no*    | Mac OS X only
  ios-i386-armv7   | *no*    | Mac OS X only
  ios-nocodesign   | *no*    | Mac OS X only
  analyze          | |
  sanitize_address | |
  sanitize_leak    | |
  sanitize_memory  | |
  sanitize_thread  | |