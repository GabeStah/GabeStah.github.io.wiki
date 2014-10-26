# New User w/ Existing SSH Key

Login to remote server as `root` user.

Create new user, generate password, and add to `sshusers` group:

```
root@host [~]# useradd -d /home/john -m john
root@host [~]# passwd john
root@host [~]# usermod -g sshusers john
```

Make new user `.ssh` directory, copy existing `authorized_keys` file, and set ownership of directory to new user:

```
root@host [~]# mkdir /home/john/.ssh
root@host [~]# cp ~/.ssh/authorized_keys /home/john/.ssh/authorized_keys
root@host [~]# chown -R john:john /home/john/.ssh
root@host [~]# chown -R john:john /home/john/.ssh/*
```

Restart SSH daemon service:

```
root@host [~]# service sshd restart
```

**Done!  Now log in as new user.**

# Create SSH UserGroup

Login to remote server as `root` user.

Create new group:

```
root@host [~]# groupadd developers
```

Add new group to the `AllowGroups` directive in `sshd_config`:

```
root@host [~]# nano /etc/ssh/sshd_config
```

Within the file:

```bash
AllowGroups developers
```

Save and restart SSH daemon service if necessary.

```
root@host [~]# service sshd restart
```