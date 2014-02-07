#Touch interface
hammer.js is loaded to enable the touch interface. This is not ideal and isn't really the long-term solution, but for now it is has improved matters. touch-punch.js should be a better option but I have never managed to get it to work. jquery-ui will include touch handling in a later release so may be the long-term solution.

#Grunt file
grunt.js is used to build releases and to install rg2 on the routegadget.co.uk sites.

## grunt build (the default grunt task)
Runs jshint followed by concat followed by uglify. The end result is rg2all.min.js which is the core script file loaded by index.php.

It is sensible to run this during development to sort out jshint problems, but most development is likely to be done with debug settings which load the raw js files rather than the minified files.

##grunt bump (and bump-major and bump-minor)
Used to increment the version number in package.json. Only really relevant when building a new release for the master branch. This version number is reported on the information dialog. It is also viewable in the rg2all.min.js file.

#grunt deploy
Used to create temporary release directories locally for upload to the routegadget.co.uk site.

#Debug

Adding a debug parameter to the call to rg2 will download the uncompressed .js files rather than rg2all.min.js. This makes debugging easier on live sites. The debug setting is also activated if you are using an rg2-override-config.php file.

example: http://www.happyherts.routegadget.co.uk/rg2?debug