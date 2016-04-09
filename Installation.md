#Installation

1. [Kali/Debian/Ubuntu](#kalidebianubuntu)
2. [Arch Linux](#arch-linux)
3. [Windows](#windows)


#Kali/Debian/Ubuntu
- **Install Core Dependencies**
```
apt-get install libssl-dev libffi-dev python-dev
```

- **Initialize Sub-modules**

```cd``` into the cloned repository and run the following command to pull down all sub-modules:
```
#~ git submodule init && git submodule update --recursive
```

- **Install Python Dependencies**

Use [virtualenvwrapper](https://virtualenvwrapper.readthedocs.org/en/latest/) to install CME's dependencies in a python [virtualenv](http://docs.python-guide.org/en/latest/dev/virtualenvs):

```
~# apt-get install virtualenvwrapper
~# source /usr/share/virtualenvwrapper/virtualenvwrapper.sh
~# mkvirtualenv CME
(CME) ~# pip install -r requirements.txt
(CME) ~# python crackmapexec.py --help
```
- **Initialize the Database**

```cd``` into the setup folder and run the ```setup_database.py``` script to initialize the database.

#Arch Linux
*TO DO*


#Windows
Although running CME on Windows should be possible, it isn't officially supported

*TO DO*