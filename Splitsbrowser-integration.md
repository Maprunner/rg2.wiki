Version 0.7.9 and above include the ability to link directly from Routegadget 2 to the new javascript-based version of Splitsbrowser. The required steps for a standalone installation are:

1. Obtain the [latest version of Splitsbrowser from Github] (https://github.com/LukeWoodward/SplitsBrowser/archive/master.zip) and extract all the files to a suitable location. Typically this would be a directory called splitsbrowser at the same level as the rg2 and kartat directories.

2. Edit your rg2-config.php file and add the following line, with the relevant directory details:
  
`define('SPLITSBROWSER_DIRECTORY', 'http://www.club.routegadget.co.uk/rg2/splitsbrowser');`

Note that if you are running on a routegadget.co.uk site you do NOT have to do step one. Instead just put the following line in rg2-config.php:
  
`define('SPLITSBROWSER_DIRECTORY', 'http://www.routegadget.co.uk/splitsbrowser');`
