On `local`:

Install `gems`:

```
gem 'sidekiq', github: 'mperham/sidekiq'
gem 'sidekiq-failures'
gem 'sidetiq'
gem 'sidekiq_monitor'
gem 'mina'
gem 'mina-sidekiq'
```

Create local deploy file:
`gabe@local:~/project$ mina init`

Change settings for `deploy.rb`, see [example file](https://gist.github.com/GabeStah/a90ba857493b3a80c8e2).

Create file: `~/project/config/initializers/sidekiq.rb`

Add content to file, specifying unique `namespace` and _incrementing_ final digit of `redis database identifier`.

```ruby
require 'sidekiq'

Sidekiq.configure_client do |config|
  config.redis = { :namespace => 'vcp', :url => 'redis://127.0.0.1:6379/0' }
end

Sidekiq.configure_server do |config|
  config.redis = { :namespace => 'vcp', :url => 'redis://127.0.0.1:6379/0' }
end
```

Create file: `~/project/config/sidekiq.yml` and populate basic settings, including `queue` information:

```yml
:pidfile: ./shared/pids/sidekiq.pid
:logfile: ./log/sidekiq.log
:queues:
  - [priority, 4]
  - [default, 1]
```

Ensure `task file` in `~/project/lib/tasks` directory exists to specify `:reset_production` task if necessary.  Example:

```ruby
namespace :app do

  desc "Reset"
  task :reset => ["db:drop", "db:create", "db:migrate", "db:test:prepare", "db:seed"]

  desc "Reset Production"
  task :reset_production => ["db:drop", "db:create", "db:migrate", "db:seed"]

end
```

Run:
`gabe@local ~/project/$ mina setup`
to generate appropriate remote directories.

**On `REMOTE` server:**

Edit the `database.yml` file at `/var/www/project/shared/config/database.yml` as appropriate from `local` file.

Make a new copy of a `sidekiq_` init.d script:
`root@server [~]# cp /etc/init.d/sidekiq_vcp /etc/init.d/sidekiq_project`

Edit new file:
`root@server [~]# nano /etc/init.d/sidekiq_project`

Update the `APP="project"` and `AS_USR="user"` directive near the top.  The rest can stay the same.

Add new `bash script` to `chkconfig`:
`root@server [~]# chkconfig --add sidekiq_project`
`root@server [~]# chkconfig --level 2345 sidekiq_project on`

Verify the addition in `chkconfig`:
`root@server [~]# chkconfig --list | grep sidekiq`

Test that the service can be started/stopped:
`root@server [~]# service sidekiq_project status`
`root@server [~]# service sidekiq_project start`
`root@server [~]# service sidekiq_project stop`

**On `LOCAL` machine:**

Time to **deploy**!
`gabe@gabe-win7-64:~/dev/projects/project$ mina deploy --verbose`

Resolve any immediate deploy problems then proceed to final steps.

# Apache Virtual Host

Make a new `.conf` virtual host file in the Apache `sites-available` directory on the `remote` server:
`root@server [~]# nano /usr/local/apache/sites-available/project.conf`

File should contain roughly this data:
```
#
#   project.voximmortalis (/etc/httpd/sites-available/project.voximmortalis.com)
#
<VirtualHost 174.136.14.142:80>
        ServerName  project.voximmortalis.com
        ServerAlias www.project.voximmortalis.com
        #Indexes + Directory Root
        DocumentRoot /var/www/project/current/public
        <Directory /var/www/project/current/public>
            AllowOverride all
 	    Options -MultiViews
        </Directory>

        #LOG FILES
        ErrorLog  /var/www/project/logs/error.log
        CustomLog /var/www/project/logs/access.log combined
</VirtualHost>
```

Next, create a `symbolic link` for that new file `.conf` file within the `sites-enabled` directory:
`root@server [~]# ln -s /usr/local/apache/sites-available/project.conf /usr/local/apache/sites-enabled/project.conf`

# Add DNS Record

Within `WHM`, click `Add DNS Zone` with base server `IP Address` and newly created subdomain: `project.domain.com`

# Restart Server

Finally, `gracefully restart` the server via `WHM`.

If all went according to plan, the `virtual host` records will kick in, point to the newly created application directory, and the new `sidekiq_` `init.d` bash script should trigger.

# Sanity Check

Check that standard domains still work.  In case of issues, a temporary solution is to **disable Included VirtualHost** records:

1. In `WHM`, go to `Apache Configuration > Include Editor > Post VirtualHost Include` and comment out the following line:
`Include /etc/httpd/sites-enabled/[^.#]*` to `#Include /etc/httpd/sites-enabled/[^.#]*`
2. Restart the server via WHM and ensure domains are back up.

***

Check that `sidekiq` services are running:
`root@server [~]# ps -ef | grep sidekiq`

The results should look something like this:
```
root      5489  9103  0 06:44 pts/0    00:00:00 grep sidekiq
deploy    8793     1  1 05:37 ?        00:01:02 sidekiq 3.2.5 projecta [0 of 25 busy]                                                                                              
deploy    8968     1  0 05:37 ?        00:00:14 sidekiq 3.2.1 projectb [0 of 25 busy]  
```

