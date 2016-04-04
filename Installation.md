#Installation

Depending on what distro you're using, install instructions vary. You will find the ones that I know work here.

##Kali Linux/Debian/Ubuntu
- **Install Core Dependencies**
```
apt-get install libssl-dev libffi-dev
```

- **Initialize Sub-modules**

```cd``` into the cloned repository and run the following command to pull down the PowerSploit submodule:
```
#~ git submodule init && git submodule update --recursive
```

- **Install Python Dependencies**

Kali (at the moment of writing) contains a very out of date Impacket package in its repositories, therefore you're going to want to use [virtualenvwrapper](https://virtualenvwrapper.readthedocs.org/en/latest/) to install CME's dependencies in a python [virtualenv](http://docs.python-guide.org/en/latest/dev/virtualenvs):

```
~# apt-get install virtualenvwrapper
~# source /usr/share/virtualenvwrapper/virtualenvwrapper.sh
~# mkvirtualenv CME
(CME) ~# pip install -r requirements.txt
(CME) ~# python crackmapexec.py --help
```
- **Initialize the Database**

```cd``` into the setup folder and run the ```setup_database.py``` script to initialize the database.