# Using Credentials

Every protocol supports using credentials in one form or another. 
For details on using credentials with a specific protocol, see the appropriate wiki section. 

Generally speaking, to use credentials, you can run the following commands:

```
crackmapexec <protocol> 172.16.0.1/24 -u username -p password
```

**Note**: When using usernames or passwords that contain special symbols, wrap them in single quotes to make your shell interpret it as a string, for
```
crackmapexec <protocol> 172.16.0.1/24 -u username -p 'Admin!123@'
```
# Using a credential set from the database
By specifying the credential ID with the ```-id``` flag you can use any credential set that's been stored in the database (saves a lot of typing):

```
crackmapexec <protocol> 172.16.0.1/24 -id 1
```

See the [database](https://github.com/byt3bl33d3r/CrackMapExec/wiki/Using-the-Database) wiki page for more information on CME's database.

# Brute Forcing & Password Spraying

All protocols support brute-forcing and password spraying.
For details on brute-forcing/password spraying with a specific protocol, see the appropriate wiki section. 

By specifying a file or multiple values CME will automatically brute-force logins for all targets using the specified protocol:

Examples:

```
crackmapexec <protocol> 172.16.0.1/24 -u username1 -p password1 password2
```
```
crackmapexec <protocol> 172.16.0.1/24 -u username1 username2 -p password1
```
```
crackmapexec <protocol> 172.16.0.1/24 -u ~/file_containing_usernames -p ~/file_containing_passwords
```
```
crackmapexec <protocol> 172.16.0.1/24 -u ~/file_containing_usernames -H ~/file_containing_ntlm_hashes
```