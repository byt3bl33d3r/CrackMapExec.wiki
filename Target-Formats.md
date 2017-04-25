# Target Formats

Every protocol supports targets by CIDR notation(s), IP address(s), IP range(s), hostname(s), a file containing a list of targets or combination of all of the latter: 

```
crackmapexec <protocol> ms.evilcorp.org
```
```
crackmapexec <protocol> 192.168.1.0 192.168.0.2
```

```
crackmapexec <protocol> 192.168.1.0/24
```
```
crackmapexec <protocol> 192.168.1.0-28 10.0.0.1-67
```

```
~# crackmapexec <protocol> ~/targets.txt
```