### Installing ubuntu-packages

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
mysql> CREATE DATABASE streama;

```

Finally, from this project, take the `ROOT.war` (located in the root of the project, or create your own by running ` grails war ROOT.war `) and copy it over to `/var/lib/tomcat7/webapps/` and restart the server with `service tomcat7 restart`.


* For installing tomcat, this tutorial is fantastic: [Tomcat7 on Ubuntu 14.04](https://www.digitalocean.com/community/tutorials/how-to-install-apache-tomcat-7-on-ubuntu-14-04-via-apt-get)

* For installing mysql, this tutorial may be partly helpful: [LAMP on Ubuntu 14.04](https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-ubuntu-14-04)

