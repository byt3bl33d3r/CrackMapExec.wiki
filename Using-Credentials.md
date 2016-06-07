# Using Credentials

The most basic way to test a set of of credentials across a network using a plaintext password:

```
crackmapexec 172.16.0.1/24 -u username -p password
```

**Note:** When using usernames or passwords that contain special symbols, wrap them in single quotes to make your shell interpret it as a string:
```
crackmapexec 172.16.0.1/24 -u username -p 'Admin!123@'
```

#Passing-the-Hash
CME supports authenticating using Passing-The-Hash attacks with the ```-H``` flag:

```
crackmapexec 172.16.0.1/24 -u username -H LMHASH:NTHASH
```

```
crackmapexec 172.16.0.1/24 -u username -H NTHASH
```

#Using a credential set from the database
By specifying the credential ID with the ```-id``` flag you can use any credential set that's been stored in the database (saves a lot of typing):

```
crackmapexec 172.16.0.1/24 -id 1
```

See the [database](https://github.com/byt3bl33d3r/CrackMapExec/wiki/Using-the-Database) wiki page for more information on CME's database.

# Null Sessions

You can log in with a null session by using '' as the username and/or password

Examples:

```
crackmapexec 172.16.0.1/24 -u '' -p ''
```

# Brute-Forcing SMB

By specifying a file or multiple values with the ```-u```, ```-p``` and ```-H``` arguments, CME will automatically brute-force SMB logins for all targets:

Examples:
```
crackmapexec 172.16.0.1/24 -u username1 -p password1 password2
```

```
crackmapexec 172.16.0.1/24 -u username1 username2 -p password1
```

```
crackmapexec 172.16.0.1/24 -u username1 username2 -H LMHASH:NTHASH LMHASH:NTHASH
```

```
crackmapexec 172.16.0.1/24 -u ~/file_containing_usernames -p ~/file_containing_passwords
```

```
crackmapexec 172.16.0.1/24 -u ~/file_containing_usernames -H ~/file_containing_ntlm_hashes
```
