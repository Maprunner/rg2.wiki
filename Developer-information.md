#Touch interface
After testing a number of possible touch interface solutions it turned out that a simple home-grown solution worked best. Therefore the touch interface does not include any libraries. This might change when jquery-ui adds support for touch, which is meant to happen somewhen.

#Grunt file
[grunt.js] (http://gruntjs.com/) is used to build releases and to install rg2 on the routegadget.co.uk sites. It would make sense to install [node.js] (http://nodejs.org/) first so that you can install things via npm.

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

#Testing
I am currently investigating [karma] (http://karma-runner.github.io/0.10/index.html) and [jasmine] (http://pivotal.github.io/jasmine/). More information to follow.