#Installation

1. [Kali/Debian/Ubuntu](#kalidebianubuntu)

#Kali/Debian/Ubuntu
- **Install Core Dependencies**
```
apt-get install libssl-dev libffi-dev python-dev
```

- **Install CME**

Use [virtualenvwrapper](https://virtualenvwrapper.readthedocs.org/en/latest/) to install CME in a python [virtualenv](http://docs.python-guide.org/en/latest/dev/virtualenvs):

```
~# apt-get install virtualenvwrapper
~# source /usr/share/virtualenvwrapper/virtualenvwrapper.sh
~# mkvirtualenv CME
(CME) #~ pip install git+https://github.com/CoreSecurity/impacket
(CME) #~ pip install crackmapexec
```