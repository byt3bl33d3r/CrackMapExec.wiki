#Installation

Depending on what distro you're using, install instructions vary. You will find the ones that I know work here.

##Kali Linux
**Before doing anything:**
```
apt-get install libssl-dev libffi-dev
```

```cd``` into the cloned repository and run the following command to pull down the PowerSploit submodule:
```
#~ git submodule init && git submodule update --recursive
```

Kali (at the moment of writing) contains a very out of date Impacket package in its repositories, therefore there are two methods of installing CrackMapExec's python dependencies:

###The "I don't care about breaking stuff" method

In the cloned CrackMapExec repo run ```pip install -r requirements.txt```

###The "I don't want to risk breaking my Kali install" method
You're going to want to use [virtualenvwrapper](https://virtualenvwrapper.readthedocs.org/en/latest/) to install CME in a python [virtualenv](http://docs.python-guide.org/en/latest/dev/virtualenvs):

```
~# apt-get install virtualenvwrapper
~# source /usr/share/virtualenvwrapper/virtualenvwrapper.sh
~# mkvirtualenv CME
(CME) ~# pip install -r requirements.txt
(CME) ~# python crackmapexec.py --help
```

Finally, ```cd``` into the setup folder and run the ```setup_database.py``` script to initialize the database.