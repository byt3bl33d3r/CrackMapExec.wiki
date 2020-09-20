# Installation

**You should only install from source if you intend to hack on the source code and/or submit a PR!**

If you just intend on using the tool, get the binaries!

# Binaries

You should be using the binaries in 99% of the cases as it requires no installation (outside of Python 3 itself).

Go to the actions tab (at the top of the repo), click on the latest build and download the appropriate binary according to your OS.

(Note: you need to be logged into Github in order to download the artifacts)

# Installing from Source

**You should only install from source if you intend on making changes to the code and/or submitting a PR**

## Important

In all of the following Bleeding-Edge install instructions, please note the `--recursive` flag passed to the `git clone` command. This flag will make `git` automatically download all of the sub-modules CME depends on. Without this flag installation will fail and heads might explode.


You're going to need to install [Poetry](https://python-poetry.org/docs/#installation) which is what CME uses to manage dependencies.

```console
#~ apt-get install -y libssl-dev libffi-dev python-dev build-essential
#~ git clone --recursive https://github.com/byt3bl33d3r/CrackMapExec
#~ cd CrackMapExec
#~ poetry install
```