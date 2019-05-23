Here's a useful script for testing the mit-test-tools snap from an X11 supporting desktop environment:

```bash
#! /bin/bash
if [ -x "$(command -v fgconsole)" ]
then
  oldvt=$(sudo fgconsole)
fi

sudo snap run mir-test-tools.basic-test || exit 1
sudo snap run mir-test-tools.gtk3-test || exit 1
sudo snap run mir-test-tools.qt-test || exit 1
sudo snap run mir-test-tools.sdl2-test || exit 1
sudo snap run mir-test-tools.smoke-test || exit 1
sudo snap run mir-test-tools.stress-test || exit 1
sudo snap run mir-test-tools.performance-test || exit 1

if [ -v oldvt ]
then
  sudo chvt $oldvt
fi

if [ -v DISPLAY ]
then
  snap run mir-test-tools.basic-test || exit 1
  snap run mir-test-tools.gtk3-test || exit 1
  snap run mir-test-tools.qt-test || exit 1
  snap run mir-test-tools.sdl2-test || exit 1
  snap run mir-test-tools.smoke-test || exit 1
  snap run mir-test-tools.stress-test || exit 1
  snap run mir-test-tools.performance-test || exit 1
fi
echo All tests passed
```