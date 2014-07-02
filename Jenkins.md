# Installation on Jenkins CI
* http://jenkins-ci.org/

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
build.py --install --toolchain default --config Release --fwd "CMAKE_USE_SYSTEM_CURL=YES"
```