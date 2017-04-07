# Using the Database
CME automatically stores all used/dumped credentials in it's database which is setup on first run. The database file is located at ```~/.cme/cme.db```.

CME also correlates which credential set has admin access over which host and vice-versa. This information is logged to the database as well.

# Querying the database
CME ships with a secondary command line script ```cmedb``` which makes it easier to query the back-end database. Typing the command ```cmedb``` will drop you into a command shell:

```
#~ cmedb
cmedb >
```
## Viewing stored credentials

The ```creds``` command lets you view all credentials stored in the database:
```
cmedb > creds

Credentials:

  CredID  Admin On     CredType    Domain           UserName             Password
  ------  --------     --------    ------           --------             --------
  1       3 Host(s)    plaintext   LAB              Administrator        P@ssw0rd         
  2       0 Host(s)    hash        LAB              yomama               e19ccf75ee54e06b06a5907af13cef42
  3       0 Host(s)    plaintext   LAB              yomama               P@ssw0rd         

cmedb > 

```

Alternatively, we can filter credentials by their type:

```
cmedb > creds plaintext

Credentials:

  CredID  Admin On     CredType    Domain           UserName             Password
  ------  --------     --------    ------           --------             --------
  1       3 Host(s)    plaintext   LAB              Administrator        P@ssw0rd         
  3       0 Host(s)    plaintext   LAB              yomama               P@ssw0rd         

cmedb > creds hash

Credentials:

  CredID  Admin On     CredType    Domain           UserName             Password
  ------  --------     --------    ------           --------             --------
  2       0 Host(s)    hash        LAB              yomama               e19ccf75ee54e06b06a5907af13cef42

cmedb > 

```

## Admin credential(s) -> Host(s)
By observing the previous output, you'll notice that the user ```Administrator``` has admin access on 3 hosts.
To retrieve the host details simply specify the username of the account as an argument to the ```creds``` commmand:

```
cmedb > creds Administrator

Credential(s):

  CredID  CredType    Domain           UserName             Password
  ------  --------    ------           --------             --------
  1       plaintext   LAB              Administrator        P@ssw0rd         


Admin Access to Host(s):

  HostID  IP               Hostname                 Domain           OS
  ------  --               --------                 ------           --
  1       192.168.10.10    DC1                      LAB              Windows 6.3 Build 9600
  3       192.168.10.11    WIN7BOX                  LAB              Windows 6.1 Build 7601
  2       192.168.10.12    WIN10BOX                 LAB              Windows 10.0 Build 10586
```

## Viewing known hosts
The details of every host that CME 'touches' is automatically logged to the database, this allows for easy correlation between a host and a specific credential set.

The ```hosts``` command lets you view all known hosts:
```
cmedb > hosts

Hosts:

  HostID  Admins         IP               Hostname                 Domain           OS
  ------  ------         --               --------                 ------           --
  1       1 Cred(s)      192.168.10.10    DC1                      LAB              Windows 6.3 Build 9600
  2       1 Cred(s)      192.168.10.12    WIN10BOX                 LAB              Windows 10.0 Build 10586
  3       1 Cred(s)      192.168.10.11    WIN7BOX                  LAB              Windows 6.1 Build 7601

cmedb > 
```
 
## Host(s) -> Admin credential(s)
Like before, by observing the above output, you'll notice we have a credential set with admin access on all three hosts. To view this credential set, simply specify the host IP or hostname as an argument to the ```hosts``` command:
````
cmedb > hosts 192.168.10.10

Host(s):

  HostID  IP               Hostname                 Domain           OS
  ------  --               --------                 ------           --
  1       192.168.10.10    DC1                      LAB              Windows 6.3 Build 9600


Credential(s) with Admin Access:

  CredID  CredType    Domain           UserName             Password
  ------  --------    ------           --------             --------
  1       plaintext   LAB              Administrator        P@ssw0rd         

cmedb > 
```