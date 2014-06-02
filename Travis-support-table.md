* https://github.com/travis-ci-tester/toolchain-table

### Mac OS X (TODO)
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
  clang_libstdcxx  | **YES** |
  custom_libcxx    | *no*    | Libcxx installation needed (TODO hunter?)
  xcode            | *no*    | Mac OS X only
  gcc              | **YES** |
  gcc48            | **YES** |
  ios              | *no*    | Mac OS X only
  ios-i386-armv7   | *no*    | Mac OS X only
  ios-nocodesign   | *no*    | Mac OS X only
  analyze          | **YES** |
  sanitize_address | **YES** |
  sanitize_leak    | **YES** |
  sanitize_memory  | **YES** |
  sanitize_thread  | **YES** |