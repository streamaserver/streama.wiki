# Installing ubuntu-packages

```
apt-get update
apt-get upgrade
reboot

//reconnect

apt-get install tomcat7
mkdir /data
mkdir /data/streama
chown tomcat7:tomcat7 /data/streama

apt-get install mysql
mysql> CREATE DATABASE menagerie;

```
* For installing tomcat, this tutorial is fantastic: [Tomcat7 on Ubuntu 14.04](https://www.digitalocean.com/community/tutorials/how-to-install-apache-tomcat-7-on-ubuntu-14-04-via-apt-get)

** For installing mysql, just run `apt-get install mysql` and follow the setup. This tutorial may be partly helpful: [LAMP on Ubuntu 14.04](https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-ubuntu-14-04)



