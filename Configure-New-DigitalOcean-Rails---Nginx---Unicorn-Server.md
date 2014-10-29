Copy SSH key from local to remote for special users (aka `rails`):

```bash
$ ssh-copy-id -i ~/.ssh/id_rsa.pub rails@123.123.123.123
```

Add privileges to `visudo`:

```bash
$ visudo
```

```bash
# User privilege specification
root    ALL=(ALL:ALL) ALL
rails   ALL=(ALL:ALL) ALL
```

[Grant proper shell access to new user](https://github.com/GabeStah/GabeStah.github.io/wiki/Fix-Unix-User-Improper-Shell-Prompt-&-Access-($)) (if necessary).

Make application directory:

```bash
$ mkdir /home/rails/apps
$ mkdir /home/rails/apps/vcp
$ chown rails:www-data /home/rails/apps
$ chown rails:www-data /home/rails/apps/*
```

Upload local app to app directory.

SSH as `rails` user and run `bundle install` in app directory:

```bash
$ ssh rails@123.123.123.123
$ cd ~/apps/vcp
$ bundle install
```

Restart unicorn.

```bash
$ sudo service unicorn restart
```