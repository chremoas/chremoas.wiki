# Ubuntu Installation

add-apt-repository ppa:longsleep/golang-backports

sudo apt-get update

sudo apt-get install golang-go

## Install the services

export GOPATH=/root/go

mkdir go

go get -t -v github.com/chremoas/auth-srv

see auth-srv.install

go get -t -v github.com/chremoas/auth-web

see auth-web.install

go get -t -v github.com/chremoas/auth-bot

see auth-bot.install

go get -t -v github.com/chremoas/chremoas

see chremoas.install

go get -t -v github.com/micro/micro

see micro.install

go install github.com/micro/micro

## Install Mysql/Mariadb

apt-get install mariadb-server

systemctl stop mysql.service

edit mariadb configurations to taste

systemctl start mysql.service

### Create the database

```
root@ubuntu-512mb-nyc2-01:~# mysql -u root
Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MariaDB connection id is 32
Server version: 10.0.29-MariaDB-0ubuntu0.16.04.1 Ubuntu 16.04

Copyright (c) 2000, 2016, Oracle, MariaDB Corporation Ab and others.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

MariaDB [(none)]> create database authservices;
Query OK, 1 row affected (0.00 sec)
```

### Create the database user

```
MariaDB [(none)]> create user 'authservices'@'localhost' identified by 'somesupersecurepassword';
Query OK, 0 rows affected (0.00 sec)

MariaDB [(none)]> grant all privileges on authservices.* to 'authservices'@'localhost';
Query OK, 0 rows affected (0.00 sec)

MariaDB [(none)]> flush privileges;
Query OK, 0 rows affected (0.00 sec)
```

### Create Database tables

```
root@ubuntu-512mb-nyc2-01:~# mysql -u authservices -p authservices < go/src/github.com/abaeve/auth-srv/sql/ddl.sql
```

Now [configure the services](ServiceConfigurations) and start them up