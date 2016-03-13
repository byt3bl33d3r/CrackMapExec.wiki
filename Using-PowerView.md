#Using PowerView

CrackMapExec has PowerView support by using the ```--powerview``` option. With it you can specify the PowerView function you want to execute on the target(s).


Example(s):
```
python crackmapexec.py 192.168.2.1 -u username -p password --powerview "Invoke-UserHunter -Domain 'LAB' -Threads 20"
```