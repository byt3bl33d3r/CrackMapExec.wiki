# Target Formats

Targets can be specified in the following formats:

```
python crackmapexec.py ms.evilcorp.org
```

```
python crackmapexec.py 192.168.1.0
```

```
python crackmapexec.py 192.168.1.0 192.168.0.2
```

```
python crackmapexec.py 192.168.1.0/24
```

```
python crackmapexec.py 192.168.1.0/24 10.0.0.1/24
```

```
python crackmapexec.py 192.168.1.0-28
```

```
python crackmapexec.py 192.168.1.0-28 10.0.0.1-67
```

```
python crackmapexec.py 192.168.0.1 10.0.0.1-28 192.168.2.0/24 ms.evilcorp.org
```

A file containing a list of targets:
```
~# cat ~/targets.txt
192.168.1.0
10.0.0.1-28
192.168.2.0/24
~# python crackmapexec.py ~/targets.txt
```