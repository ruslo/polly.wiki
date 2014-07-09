* Custom script `jenkins.py` with method `run` in top directory:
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
* Polly script for building and testing cmake project. Read environment variables: `TOOLCHAIN` and `CONFIG`:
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

* Same, but with download and unpack (prototype, untested):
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