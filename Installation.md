# Installation

1. [Kali/Debian/Ubuntu](#kalidebianubuntu)

# Kali/Debian/Ubuntu
## Install Core Dependencies
```
apt-get install -y libssl-dev libffi-dev python-dev build-essential
```

## Install CME

- **Latest Stable Version**
```
pip install crackmapexec
```

- **Bleeging-Edge**

Use [virtualenvwrapper](https://virtualenvwrapper.readthedocs.org/en/latest/) to install CME in a python [virtualenv](http://docs.python-guide.org/en/latest/dev/virtualenvs):

```
#~ git clone https://github.com/byt3bl33d3r/CrackMapExec
#- cd CrackMapExec && git submodule init && git submodule update --recursive
#~ python setup.py install
```