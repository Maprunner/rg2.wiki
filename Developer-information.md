#Grunt file
grunt.js is used to build releases and to install rg2 on the routegadget.co.uk sites.

## grunt build (the default grunt task)
Runs jshint followed by concat followed by uglify. The end result is rg2all.min.js which is the core script file loaded by index.php.

It is sensible to run this during development to sort out jshint problems, but most development is likely to be done with debug settings which load the raw js files rather than the minified files.

##grunt bump 

#Debug

Adding a debug parameter to the call to rg2 will download the uncompressed .js files rather than rg2all.min.js. This makes debugging easier on live sites. The debug setting is also activated if you are using an rg2-override-config.php file.

example: http://www.happyherts.routegadget.co.uk/rg2?debug