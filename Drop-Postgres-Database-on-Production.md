Login as deploy user (or superuser) to shell.

Run kill process command:

```shell
$ ps xa | grep postgres: | grep database_name | grep -v grep | awk '{print $1}' | sudo xargs kill
```

Run `dropdb` command:

```shell
$ dropdb database_name
```

Navigate to rails application current directory and create database.

```shell
$ cd /var/www/app_name/current
/var/www/app_name/current$ rake RAILS_ENV=production db:create
```

Now in deploy run appropriate `db:migrate` and/or `db:seed` tasks:

```ruby
  after :restart, :clear_cache do
    on roles(:web), in: :groups, limit: 3, wait: 10 do
      within release_path do
        execute :rake, "db:migrate RAILS_ENV=production"
        execute :rake, "db:seed RAILS_ENV=production"
      end
    end
  end
```