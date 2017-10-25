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

It is highly reccomended to use [pipenv](https://docs.pipenv.org/) to install CME so it's dependencies don't create conflicts with your system packages. 

```
#~ apt-get install -y libssl-dev libffi-dev python-dev build-essential
#~ pip install --user pipenv
#~ git clone --recursive https://github.com/byt3bl33d3r/CrackMapExec
#~ cd CrackMapExec && pipenv install
#~ pipenv shell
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
#~ pip install --user pipenv
#~ git clone --recursive https://github.com/byt3bl33d3r/CrackMapExec
#~ cd CrackMapExec && pipenv install
#~ pipenv shell
#~ python setup.py install
```

# Arch Linux

It is highly reccomended to use [virtualenvwrapper](https://virtualenvwrapper.readthedocs.org/en/latest/) to install CME in a python [virtualenv](http://docs.python-guide.org/en/latest/dev/virtualenvs)

- **Latest Stable Version**
```
pip install crackmapexec
```

- **Bleeging-Edge**
```
#~ pip install --user pipenv
#~ git clone --recursive https://github.com/byt3bl33d3r/CrackMapExec
#~ cd CrackMapExec && pipenv install
#~ pipenv shell
#~ python setup.py install
```