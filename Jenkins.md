# Installation on Jenkins CI
* http://jenkins-ci.org/

### Creating user
* [mac](https://github.com/ruslo/polly/wiki/Jenkins-%28creating-user-on-mac%29)
* [linux](https://github.com/ruslo/polly/wiki/Jenkins-%28creating-user-on-linux-ubuntu%29)

### SSH
#### Mac
* restart:
```
sudo launchctl stop com.openssh.sshd
sudo launchctl start com.openssh.sshd
```

### Python build
```python
import imp
import os
import tarfile
import urllib2
from cStringIO import StringIO

ver = '0.5.0'
url = 'https://github.com/ruslo/polly/archive/v{}.tar.gz'.format(ver)
tarfile.open(fileobj=StringIO(urllib2.urlopen(url).read())).extractall()
script = os.path.join(os.getcwd(), 'polly-{}'.format(ver), 'bin', 'jenkins.py')
imp.load_source('jenkins', script).run()
```

### CMake install
```bash
build.py --install --toolchain default --config Release --verbose --fwd "CMAKE_USE_SYSTEM_CURL=YES"
```

### Combination filter
```
(
    label=="mac" && (
        TLC=="analyze" ||
        TLC=="clang_libstdcxx" ||
        TLC=="default" ||
        TLC=="gcc" ||
        TLC=="ios" ||
        TLC=="libcxx" ||
        TLC=="sanitize_address" ||
        TLC=="xcode"
    )
)
||
(
    label=="linux" && (
        TLC=="analyze" ||
        TLC=="clang_libstdcxx" ||
        TLC=="default" ||
        TLC=="gcc" ||
        TLC=="sanitize_address" ||
        TLC=="sanitize_leak" ||
        TLC=="sanitize_memory" ||
        TLC=="sanitize_thread"
    )
)
||
(
    label=="windows" && (
        TLC=="cygwin" ||
        TLC=="default" ||
        TLC=="mingw" ||
        TLC=="nmake-vs2013-x64" ||
        TLC=="vs-12-2013" ||
        TLC=="vs-12-2013-win64"
    )
)
```