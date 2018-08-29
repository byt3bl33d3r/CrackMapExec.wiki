# Installation
1. [Kali](#kali)
2. [Debian/Ubuntu](#debianubuntu)
3. [Arch Linux](#arch-linux)
4. [Mac OSX](#mac-osx)

# Important

In all of the following Bleeding-Edge install instructions, please note the `--recursive` flag passed to the `git clone` command. This flag will make `git` automatically download all of the sub-modules CME depends on. Without this flag installation will fail and heads might explode.


# Kali

- **Latest Stable Version**
```
#~ apt-get install crackmapexec
```

- **Bleeging-Edge**

It is highly recommended to use [pipenv](https://docs.pipenv.org/) to install CME so it's dependencies don't create conflicts with your system packages. 

```
#~ apt-get install -y libssl-dev libffi-dev python-dev build-essential
#~ pip install --user pipenv
#~ git clone --recursive https://github.com/byt3bl33d3r/CrackMapExec
#~ cd CrackMapExec && pipenv install
#~ pipenv shell
#~ python setup.py install
```

# Debian/Ubuntu

It is highly reccomended to use [pipenv](https://docs.pipenv.org/) to install CME so it's dependencies don't create conflicts with your system packages. 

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

It is highly reccomended to use [pipenv](https://docs.pipenv.org/) to install CME so it's dependencies don't create conflicts with your system packages. 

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

# Mac OSX

It is highly reccomended to use [pipenv](https://docs.pipenv.org/) to install CME so it's dependencies don't create conflicts with your system packages. 

- **Latest Stable Version**
```
pip install --user crackmapexec
```

- **Bleeging-Edge**
```
#~ pip install --user pipenv
#~ git clone --recursive https://github.com/byt3bl33d3r/CrackMapExec
#~ cd CrackMapExec && pipenv install
#~ pipenv shell
#~ python setup.py install
```