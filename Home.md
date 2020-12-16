# SSH/scp/sftp from a Mac to the foundry server

With SSH enabled, you can also use secure copy (`scp`) and secure FTP (`sftp`) from the terminal.  For aws, the user you need is ec2-user

## 2 ways, quick and better...

### Quick: ssh by explicitly using the key

In this example, I called the key foundry when setting up.  Save the pem file in a safe place.  I recommend `~/.ssh` with your other private keys.

`$ ssh -i ~/.ssh/foundry.pem ec2-user@servername`

### Better: Save your identity in .ssh/config

Add this stanza to your `~/.ssh/config`

```
Host foundry
    HostName fully.qualified.dns.name
    User ec2-user
    IdentityFile ~/.ssh/foundry.pem
```

then you can do things like

`$ ssh foundry`

quick copy local file to the home folder on the remote server 

`$ scp localfile foundry:~/localfile`

and finally

`$ sftp foundry`

