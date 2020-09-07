# Installation

**You should only install from source if you intend to hack on the source code and/or submit a PR!**

If you just intend on using the tool, get the binaries!

# Binaries

You should be using the binaries in 99% of the cases as it requires no installation (outside of Python 3 itself).

Go to the actions tab (at the top of the repo), click on the latest build and download the appropriate binary according to your OS.

(Note: you need to be logged into Github in order to download the artifacts)

# Installing from Source

1. [Kali / Parrot](#kali)
2. [Debian/Ubuntu](#debianubuntu)
3. [Arch Linux](#arch-linux)
4. [Mac OSX](#mac-osx)

## Important

In all of the following Bleeding-Edge install instructions, please note the `--recursive` flag passed to the `git clone` command. This flag will make `git` automatically download all of the sub-modules CME depends on. Without this flag installation will fail and heads might explode.


## Kali / Parrot

```
#~ apt-get install -y libssl-dev libffi-dev python-dev build-essential
#~ git clone --recursive https://github.com/byt3bl33d3r/CrackMapExec
#~ cd CrackMapExec
#~ python3 setup.py install
```

## Mac OSX

- **Latest Stable Version**
```
#~ apt-get install -y libssl-dev libffi-dev python-dev build-essential
#~ git clone --recursive https://github.com/byt3bl33d3r/CrackMapExec
#~ cd CrackMapExec
#~ python3 setup.py install
```
