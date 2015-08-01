This tutorial was written by [rhulha](https://github.com/rhulha)

uncomment the ssl connector in `/etc/tomcat7/server.xml`


### generate key
```
cd /usr/share/tomcat7
keytool -keysize 2048 -genkey -alias tomcat -keyalg RSA -storepass changeit -keystore .keystore
```

Do not enter your name, instead use the domain name. For example mystreama.net

### sign key
```
keytool -certreq -keyalg RSA -alias tomcat -file csr.csr -storepass changeit -keystore .keystore
```


upload csr.csr to startssl, download the response.crt, the ca.crt and the sub ca crt file.

### Add certificate
```
keytool -import -trustcacerts -alias startcom.ca -file ca.crt -storepass changeit -keystore .keystore
keytool -import -alias startcom.ca.sub -file sub.crt -storepass changeit -keystore .keystore
keytool -import -alias tomcat -file response.crt -storepass changeit -keystore .keystore

service tomcat7 restart
```