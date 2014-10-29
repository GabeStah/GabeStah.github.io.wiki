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

Precompile assets on remote server:

```bash
~/apps/vcp$ RAILS_ENV=production bundle exec rake assets:precompile
```

Install Redis:
```bash
$ sudo apt-get install redis-server
$ redis-cli
```
Should see output for successful install:
```bash
127.0.0.1:6379> 
127.0.0.1:6379> exit
```

Generate auto-boot Redis script:
```bash
$ wget -O /etc/init.d/redis-server https://gist.github.com/lsbardel/257298/raw/d48b84d89289df39eaddc53f1e9a918f776b3074/redis-server-for-init.d-startup
```

Generate auto-boot Sidekiq script:
```bash
$ wget -O /etc/init/sidekiq-vcp.conf https://gist.githubusercontent.com/GabeStah/9502b6b7f5cfa3ed0f74/raw/50eb0f0ad41e6a99dfb3dabf7611b9d7ab3b8000/sidekiq.conf
```

Edit the user, group, and app_path:
```bash
setuid rails
setgid rails
env HOME=/home/rails/apps/vcp
```
### Configure timezone

Copy to `localtime` file:
```bash
$ cp -p /usr/share/zoneinfo/America/Los_Angeles /etc/localtime 
```

Set default server timezone:
```bash
$ nano /etc/timezone
```
```bash
America/Los_Angeles
```

Restart unicorn.

```bash
$ sudo service unicorn restart
```