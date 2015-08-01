Unfortunately, the application does not convert your videos for you (yet!). In order to get the videos working, you might have to convert them yourself. For compatible codecs, see [HTML5 Video Browser Support](https://en.wikipedia.org/wiki/HTML5_video#Browser_support)


## Batch-Conversion H.264
I've written a bash-script [html5VideoHandBrakeFolder.sh](https://gist.github.com/dularion/6237d651c385d2552916) that loops over the contents of a given folder and converts them to H.264. It requires HandBrakeCLI. 

Usage: 
```
 ./html5VideoHandBrakeFolder.sh  directory
```