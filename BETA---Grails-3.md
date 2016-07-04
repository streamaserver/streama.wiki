Welcome to our Wiki for the grails3 BETA version of the app! 
Here you will find deployment info as well as other FAQs.

I reworked the entire application to run with grails3. please use with caution, especially when using an existing database. please backup everything before playing around with this beta :)

#Deployment
Now running the application is easier than ever, you even have the option to run it with an embedded database, so no need for mysql! 
####  for embedded database
all you need is java! 
just run the following command and you're all good to go! 
```
java -Dgrails.env=production-no-mysql -jar streama-[version].war
```
Note: the database is not in-memory but a separate file created next to your war file, so your data isn't lost when you restart the app.


####  for mysql database
you will need java and mysql. 
just run the following command and you're all good to go! 
```
java -Dgrails.env=prod -jar streama-[version].war
```

#FAQ
#### 1. How do I hook in my existing file system, so that I don't need to re-upload each Video file? 
Thanks to @jendib you can now use the "Local Video Files" Directory in the settings page! Just point it to the root directory of your media collection and you will have a nifty file-browser the the manage-files popup for each episode/movie

#### 2. So what about Video encoding and HTML5? Any news on auto-conversion? 
Auto-Conversion is still something that I want to see for streama, but there is so much to consider when it comes to self-hosted instances, such as CPU-power for conversion, local dependencies such as ffmpeg, potentially using nodejs as the crawler/worker ... I am still planning this and trying to figure out a way to make it as comfortable to host as possible, but for now it is still up to you to convert videos into html5.  

