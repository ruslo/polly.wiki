# Installation on Jenkins CI
* [Jenkins](http://jenkins-ci.org/)

### Plugins
* [Git](https://wiki.jenkins-ci.org/display/JENKINS/Git+Plugin)
* [GitHub](https://wiki.jenkins-ci.org/display/JENKINS/GitHub+Plugin)
* [Matrix Project](https://wiki.jenkins-ci.org/display/JENKINS/Matrix+Project+Plugin)
* [Matrix Reloaded](https://wiki.jenkins-ci.org/display/JENKINS/Matrix+Reloaded+Plugin)

### Project
* Open URL `http://yourjenkins/server` and choose `New Item`:

![new item](https://cdn.mediacru.sh/CM6mDesZKieE.png)

* Then `Build multi-configuration project`:

![multi configuration project](https://cdn.mediacru.sh/rqTtUtDzDxFQ.png)

* Enter the path to your repo in `Source Code Management` section and other parameters you need.
* Since project use CMake to build it's necessary to remove temporary directories before start.
So add `Clean before checkout` in `Additional Behaviours`:

![clean before checkout](https://cdn.mediacru.sh/28sFCO4ZKJFE.png)

### Python build

#### Custom testing

Custom script `jenkins.py` with method `run` in top directory:

```python
import imp
import os
import sys

print('[jenkins] Python executable: {}'.format(sys.executable))
print('[jenkins] Python version: {}.{}'.format(sys.version_info.major, sys.version_info.minor))

path = os.getenv('PATH')
print('[jenkins] Path: {}'.format(path))

script = os.path.join(os.getcwd(), 'jenkins.py')
if not os.path.exists(script):
  sys.exit('[jenkins] Script `{}` not found'.format(script))

imp.load_source('jenkins', script).run()
```

Polly script for building and testing cmake project. Read environment variables: `TLC` (TooLChain) and `CFG` (ConFiG):
```python
import imp
import os
import sys

print('[jenkins] Python executable: {}'.format(sys.executable))
print('[jenkins] Python version: {}.{}'.format(sys.version_info.major, sys.version_info.minor))

path = os.getenv('PATH')
print('[jenkins] Path: {}'.format(path))

polly_root = os.getenv('POLLY_ROOT')
print('[jenkins] POLLY_ROOT: {}'.format(polly_root))

script = os.path.join(polly_root, 'bin', 'jenkins.py')
if not os.path.exists(script):
  sys.exit('[jenkins] Script {} not found'.format(script))

imp.load_source('jenkins', script).run()
```

Same, but with download and unpack:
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
        TLC=="vs2013x64" ||
        TLC=="vs2013"
    )
)
```

### Other
* [windows path too long for git](http://stackoverflow.com/a/22831095/2288008)
* [creating user on mac](https://github.com/ruslo/polly/wiki/Jenkins-%28creating-user-on-mac%29)
* [creating user on linux](https://github.com/ruslo/polly/wiki/Jenkins-%28creating-user-on-linux-ubuntu%29)
* restart ssh on mac:
```
sudo launchctl stop com.openssh.sshd
sudo launchctl start com.openssh.sshd
```
