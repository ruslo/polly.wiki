# Installation on Jenkins CI
* http://jenkins-ci.org/

### Creating user
#### Mac OS X
Create (using `id` command check new user's `UniqueID` is really unique):
```bash
sudo dscl . -create /Users/jenkins-bot
sudo dscl . -create /Users/jenkins-bot UserShell /bin/bash
sudo dscl . -create /Users/jenkins-bot RealName "Jenkins Bot"
sudo dscl . -create /Users/jenkins-bot UniqueID "1010"
sudo dscl . -create /Users/jenkins-bot PrimaryGroupID 508
sudo dscl . -create /Users/jenkins-bot NFSHomeDirectory /Users/jenkins-bot
```

Create password:
```bash
sudo passwd jenkins-bot
```

Verify created `id`:
```bash
id jenkins-bot
```

Create user directory:
```bash
sudo mkdir /Users/jenkins-bot
sudo chown -R jenkins-bot:508 /Users/jenkins-bot
```

Test it:
```bash
su jenkins-bot
sudo ls
# Expected error: `jenkins-bot is not in the sudoers file`
cat /Users/anotheruser/.ssh/id_rsa
# Expected error: `Permission denied`
chmod 777 /Users/anotheruser/.ssh/id_rsa
# Expected error: `Permission denied`
which python
# OK
python
# OK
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