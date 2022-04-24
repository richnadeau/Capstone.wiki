# CVE-2019-10863

Software Used:

Ubuntu 20.04 LTS Server

Mysql version 8.0.26

Apache2

PHP 7.2.24

TeemIP 2.3.1.-1811

### Configuration

First, go to `/etc/sysconfig/network-scripts/ifcfg-ensX` where X is your network adapter. You will want to change `ONBOOT` was you to "yes". This will allow the box to obtain an ip address when booted up. The file should look something like [this](https://github.com/richnadeau/Capstone/blob/main/CVE-2019-10863/Ansible/files/ifcfg-ens160) when finished.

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
CREATE USER 'teemipuser'@'localhost' IDENTIFIED BY 'password';
GRANT ALL ON teemipdb.* TO 'teemipuser'@'localhost';
Flush privileges;
Exit
```

Next we will need to edit `/etc/my.cnf.d/mysql-server.cnf` to look like [this](https://github.com/richnadeau/Capstone/blob/main/CVE-2019-10863/Ansible/files/mysql-server.cnf).

Restart httpd and mysqld

```
sudo service httpd restart
sudo service mysqld restart
```

Now download the vulnerable version of TeemIP, make a directory for it in html directory, and unzip it there (make sure apache owns folder as well).



```
wget https://www.exploit-db.com/apps/5006faafdc6b3662e5822d33a052cfbb-TeemIp-2.3.1-1811.zip
sudo mkdir /var/www/html/teemip
sudo unzip 5006faafdc6b3662e5822d33a052cfbb-TeemIp-2.3.1-1811.zip -d /var/www/html/teemip/
chown -R apache:apache /var/www/html/teemip/
```

Add firewall rules for http via firewall-cmd

```
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload
```

Set selinux to permissive by editing `/etc/selinux/config` to look like [this](https://github.com/richnadeau/Capstone/blob/main/CVE-2019-10863/Ansible/files/config).

Reboot the machine using `sudo reboot`.

After the reboot, navigate to the server's IP address and do the graphical installation.

### Exploitation

To gain remote access to the server, users will need to import a modified Metasploit module. The modified Metasploit module can be found here.

When imported, set these following options.

```
SET RHOSTS <remote server ip>
SET username <admin username>
SET password <admin password>
SET TARGETURI /teemip/web
exploit
```

![image](https://user-images.githubusercontent.com/54722625/164992953-f5988568-18e0-44c3-874a-6b7a4c269ed9.png)
