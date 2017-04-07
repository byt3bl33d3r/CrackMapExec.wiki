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
~# apt-get install virtualenvwrapper
~# source /usr/share/virtualenvwrapper/virtualenvwrapper.sh
~# mkvirtualenv CME
(CME) #~ pip install crackmapexec
```