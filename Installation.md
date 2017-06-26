# Installation
1. [Kali](#kali)
1. [Debian/Ubuntu](#debianubuntu)
2. [Arch Linux](#arch-linux)

# Kali

- **Latest Stable Version**
```
#~ apt-get install crackmapexec
```

- **Bleeging-Edge**

It is highly reccomended to use [virtualenvwrapper](https://virtualenvwrapper.readthedocs.org/en/latest/) to install CME in a python [virtualenv](http://docs.python-guide.org/en/latest/dev/virtualenvs)

```
#~ apt-get install -y libssl-dev libffi-dev python-dev build-essential
#~ git clone https://github.com/byt3bl33d3r/CrackMapExec
#- cd CrackMapExec && git submodule init && git submodule update --recursive
#~ python setup.py install
```

# Debian/Ubuntu

It is highly reccomended to use [virtualenvwrapper](https://virtualenvwrapper.readthedocs.org/en/latest/) to install CME in a python [virtualenv](http://docs.python-guide.org/en/latest/dev/virtualenvs)

- **Latest Stable Version**
```
#~ apt-get install -y libssl-dev libffi-dev python-dev build-essential
#~ pip install crackmapexec
```

- **Bleeging-Edge**
```
#~ apt-get install -y libssl-dev libffi-dev python-dev build-essential
#~ git clone https://github.com/byt3bl33d3r/CrackMapExec
#- cd CrackMapExec && git submodule init && git submodule update --recursive
#~ python setup.py install
```

# Arch Linux
## Install CME

It is highly reccomended to use [virtualenvwrapper](https://virtualenvwrapper.readthedocs.org/en/latest/) to install CME in a python [virtualenv](http://docs.python-guide.org/en/latest/dev/virtualenvs)

- **Latest Stable Version**
```
pip install crackmapexec
```

- **Bleeging-Edge**
```
#~ git clone https://github.com/byt3bl33d3r/CrackMapExec
#- cd CrackMapExec && git submodule init && git submodule update --recursive
#~ python setup.py install
```