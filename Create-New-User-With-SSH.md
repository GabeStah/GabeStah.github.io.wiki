# New User w/ Existing SSH Key

Login to remote server as `root` user.

Create new user, generate password, and add to `sshusers` group:

```
root@host [~]# useradd -d /home/john -m john
root@host [~]# passwd john
root@host [~]# groupadd -g sshusers john
```

Login to the new user via the su command:

`root@host [~]# su - john`

Create .ssh directory:

```
john@host [~]# ls -l
john@host [~]# mkdir .ssh
```

Paste RSA public_key into authorized_keys file:

`john@host [~]# nano ~/.ssh/authorized_keys`

Set appropriate /.ssh permissions:

```
john@host [~]# chmod 700 ~/.ssh
john@host [~]# chmod 600 ~/.ssh/*
john@host [~]# ls -ld ~/.ssh & ls -l ~/.ssh
```

Restart SSH service.

Login as new user.

# New User w/ New SSH Key

Copy public key (id_rsa.pub) into clipboard.

Login to remote server as root user.

Add username to AllowGroups directive in /etc/ssh/sshd_config:

`root@host [~]# nano /etc/ssh/sshd_config`

Within sshd_config file:

`AllowGroups sshusers`

Create new user (do not locked (-l) passwd):

```
root@host [~]# adduser john
root@host [~]# passwd john
```

Add new user to sshusers group:

`root@host [~]# usermod -a -G sshusers john`

Login to the new user via the su command:

`root@host [~]# su - john`

Create .ssh directory:

```
john@host [~]# ls -l
john@host [~]# mkdir .ssh
```

Paste RSA public_key into authorized_keys file:

`john@host [~]# nano ~/.ssh/authorized_keys`

Set appropriate /.ssh permissions:

```
john@host [~]# chmod 700 ~/.ssh
john@host [~]# chmod 600 ~/.ssh/*
john@host [~]# ls -ld ~/.ssh & ls -l ~/.ssh
```

Restart SSH service.

Login as new user.
