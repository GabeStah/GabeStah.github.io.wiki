# Create User

Login to remote server as `root` and enter the `mysql` environment:

```
root@host [~]# mysql --user=root mysql
```

Create account(s).  `@localhost` and `@%` combined allow user to connect from any host:

```
mysql> CREATE USER 'john'@'localhost' IDENTIFIED BY 'password';
mysql> CREATE USER 'john'@'%' IDENTIFIED BY 'password';
```

Grant privileges:

```
mysql> GRANT ALL PRIVILEGES ON database.* TO 'john'@'localhost' WITH GRANT OPTION;
mysql> GRANT ALL PRIVILEGES ON database.* TO 'john'@'%' WITH GRANT OPTION;
```