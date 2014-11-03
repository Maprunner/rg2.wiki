# Security
RG2 uses similar principles to RG1. It stores an encrypted password file (rg2userinfo.txt) in the kartat directory. User names and passwords must be at least five characters. If the file does not exist then it is created the first time that anyone tries to log in. The file can be deleted at any time if you have the necessary privileges. This would normally be via an FTP account. There is no ability to reset or retrieve passwords (other than by deleting the user file), and only one user can be created.

This is NOT the same login and password as an RG1 account.

If you are having problems then the first thing to do is log on to your site via FTP and delete the rg2userinfo.txt file. You will then be able to create a new user name and password.

# Caching

You can improve the RG2 response time quite a lot (at least 0.5 seconds for big events!) by enabling caching of the JSON files. To do this create a directory called "cache" in the kartat directory. Every time RG2 gets a request it will look for a cached JSON file first, and will only recreate details from the .txt files if it cannot find one. The save functions delete the cached files every time something changes, so it should all work automatically. You can always delete any of the .json files or the whole cache directory at any time to force things to be done from first principles.

# Accessing manager functionality
The login page can be accessed by adding "?manage" to the normal web address (e.g. http://www.club.routegadget.co/uk/rg2?manage).

There is an [introductory video] (http://screencast-o-matic.com/u/VJsd/RG2-Cassiobury-Manager-Demo) that shows an event being set up.

Once you have logged in you will have access to three tabs:

1. Add event
2. Edit event
3. Add map

# Add event
Supported formats:
* Results file: Sportident CSV file, or any other CSV file that meets the [BOF results file requirements] (http://www.britishorienteering.org.uk/images/uploaded/downloads/events_results_submission_file_specification.pdf). RG2 will automatically detect if you are using commas or semicolons as the separator. If you are using [Autodownload] (http://www.sportident.co.uk/autodownload/) then you need to generate the file using the "Export OE splits" option.
* Results file: IOF XML 2.0.3 and IOF XML 3.0. Tested successfully with [Autodownload] (http://www.sportident.co.uk/autodownload/) and [SportSoftware] (http://www.sportsoftware.de/) files.
* Course file: IOF XML 2.0.3 (tested from [OCAD] (https://www.ocad.com/en/), [Condes] (http://www.condes.net/) and [Purple Pen] (http://purplepen.golde.org/)) and IOF XML 3.0 (tested from OCAD).

If you have a georeferenced map and course file (IOF XML 3.0) then the controls will be automatically aligned when you import them.

# Edit event
Select the required event in the dropdown.

The available options are then:
* Edit event details
* Delete route
* Delete event.

# Add map
This currently supports JPG and GIF files. The original Routegadget converted all maps to JPG. RG2 now keeps a GIF file if that is what was initially uploaded, so this should allow smaller file sizes. It also creates a JPG file from the GIF file for compatibility with the original Routegadget.

If the map is georeferenced then it is possible to read in the associated world file. This will allow alignment of courses and GPS files. The world file can be created as part of the OCAD export to JPG or GIF. A JGW or GFW file will be created in the same directory as the JPG or GIF file. Other methods are possible.

You need to specify the co-ordinate system used when producing the map. Two formats are built in by default:
* GB National Grid (EPSG:27700)
* Google (EPSG:900913).

You can also define your own co-ordinate system in the configuration file. This is done by defining a [proj4 EPSG co-ordinate reference system] (http://spatialreference.org/ref/epsg/) and an associated parameter string. For example, for [EPSG:27700] (http://spatialreference.org/ref/epsg/27700/) the parameter string can be found by following the [proj4 link] (http://spatialreference.org/ref/epsg/27700/proj4/).

For the GB National Grid you would need to add the following  definitions to rg2-config.php:
* define('EPSG_CODE', "EPSG:27700");
* define('EPSG_PARAMS', "+proj=tmerc +lat_0=49 +lon_0=-2 +k=0.9996012717 +x_0=400000 +y_0=-100000 +ellps=airy +datum=OSGB36 +units=m +no_defs ");