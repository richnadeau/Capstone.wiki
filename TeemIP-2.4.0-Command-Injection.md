# 2019-10863

Software Used:

Ubuntu 20.04 LTS Server

Mysql version 8.0.26

Apache2

PHP 7.2.24

TeemIP 2.3.1.-1811

### Configuration

First, go to `/etc/sysconfig/network-scripts/ifcfg-ensX' where X is your network adapter. You will want to change `ONBOOT` was you to "yes". This will allow the box to obtain an ip address when booted up.

Next let's perform updates and get our required packages.

```
sudo yum update -y
sudo yum install httpd php mysql mysql-server -y
sudo yum install php-dom php-mysqli php-soap php-ldap php-zip php-json php-gd  -y
```

Next, let's start and enable httpd and mysql.

```
sudo service httpd start
sudo chkconfig httpd on
sudo service mysqld start
sudo chkconfig mysqld on
```

Now do `mysql_secure_installation`. Make root password, and select y for all options.

Log into mysql as root via `mysql -u root -p` and do the following queries.

```
CREATE DATABASE teemipdb;
CREATE USER ‘teemipuser’@’localhost’ IDENTIFIED BY ‘password’;
GRANT ALL ON teemipdb.* TO ‘teemipuser’@’localhost’;
Flush privileges;
Exit
```