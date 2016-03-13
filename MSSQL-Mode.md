#MSSQL DBs

As of CME version 2.3, you're now able to discover, authenticate, execute queries and commands through TCP enabled MSSQL Databases!

Additionally, if the account you're authenticating as has enough privileges, you can execute commands on the system by using **xp_cmdshell** ! 

The ```--mssql``` option, switches CME into **MSSQL Mode** : any additional option you now provide will be executed and/or enumerated through the MSSQL DB!

 