Welcome to our Wiki for the grails3 BETA version of the app! 
Here you will find deployment info as well as other FAQs.

I reworked the entire application to run with grails3. please use with caution, especially when using an existing database. please backup everything before playing around with this beta :)

#Deployment
Now running the application is easier than ever, you even have the option to run it with an embedded database, so no need for mysql! 

### Step 1: download the binary & config
From the [releases page](https://github.com/dularion/streama/releases), find the newest BETA release and download the .war file and the configuration YAML. 

```
 wget https://github.com/dularion/streama/releases/download/v1.0.6/streama-1.0.6.war
 wget https://github.com/dularion/streama/releases/download/v1.0.6/application.yml
```
### Step 2: java
all you need is java! 
Make sure you got java8 up and running in your command line. Using OpenJDK works just fine! 
```
sudo apt-get install openjdk-8-jdk
```
### Step 3: run without Mysql
when running, you can choose between h2 and mysql. H2 is an embedded database that persists the data in a file on your harddrive. This is the easiest way to get up and running. 
##### Running with H2 as Database
```bash
# just run, war is executable!
sudo ./streama-[version].war
```

And you're done! Once you see the console output `Grails application running at http://localhost:8080 in environment: production` you are set to go! just navigate to yourDomainName.com:8080 and you're set :) 

### Step 3 alternative: run with Mysql
##### Running with MySQL as Database
For this you will need to install mysql and have a database called streama with the username 'root' no password. 
```bash
# first install mysql
sudo apt-get install mysql-server
sudo mysql_secure_installation
sudo mysql_install_db
```

then enable the mysql block in the config (and remove h2 block if desired)

```yml
# BEFORE
environments:
    production:
        dataSource:
#            driverClassName:  'com.mysql.jdbc.Driver'
#            url: jdbc:mysql://localhost/streama
#            username: root
#            password:
            driverClassName:  'org.h2.Driver'
            url: jdbc:h2:./streama;MVCC=TRUE;LOCK_TIMEOUT=10000;DB_CLOSE_ON_EXIT=FALSE
            username: root
            password:


# AFTER 
environments:
    production:
        dataSource:
            driverClassName:  'com.mysql.jdbc.Driver'
            url: jdbc:mysql://localhost/streama
            username: root
            password:

```

then run
```bash
# just run, war is executable!
sudo ./streama-[version].war
```

#FAQ
#### 1. How do I hook in my existing file system, so that I don't need to re-upload each Video file? 
Thanks to @jendib you can now use the "Local Video Files" Directory in the settings page! Just point it to the root directory of your media collection and you will have a nifty file-browser the the manage-files popup for each episode/movie

#### 2. So what about Video encoding and HTML5? Any news on auto-conversion? 
Auto-Conversion is still something that I want to see for streama, but there is so much to consider when it comes to self-hosted instances, such as CPU-power for conversion, local dependencies such as ffmpeg, potentially using nodejs as the crawler/worker ... I am still planning this and trying to figure out a way to make it as comfortable to host as possible, but for now it is still up to you to convert videos into html5.  

#### 3. How do I change the default MySQL credentials root & no-password to something more production worthy? 
If your MySQL differs from the default 'root'@'localhost' with database 'streama' then you can use the attached application.yml to override the connection values. When running the app using `java -Dgrails.env=prod -jar streama-[version].war` make sure that the application.yml resides in the same directory as the .war file-


#### 4. I get a 500 when starting the app using the above commands
This is a common error when you try to run the app from a different directory. Make sure you first `cd` into the directory, where your .war file resides, and then run one of the above commands. 



#### 5. How to run in background
easiest is by installing something like byobu or screen and running it in one of the tabs :) 
ALternatively, you can configure the programme as a service via init.d. There are several tutorials for that online for your perusal :) 


#### 6. How do I change the port? 
You need to use application.yml alongside the war file. just add the following:
```yml
//application.yml

environments:
   production:
      server:
          port: 80
```

