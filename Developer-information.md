#Grunt file
grunt.js is used to build releases and to install rg2 on the routegadget.co.uk sites.

#Debug

Adding a debug parameter to the call to rg2 will download the uncompressed .js files rather than rg2all.min.js. This makes debugging easier on live sites. The debug setting is also activated if you are using an rg2-override-config.php file.

example: http://www.happyherts.routegadget.co.uk/rg2?debug