# Important
Manager functionality is still under development and is not yet ready to replace RG1. Make sure you back up your kartat directory before trying the RG2 manager functionality. I suggest you only use it to set up test events at present. Make sure you have at least version 0.6.0 of RG2. You can check this on the "about" dialog that comes up when you click the question mark in the top right of the screen.

# Security
RG2 uses similar principles to RG1. It stores an encrypted password file (rg2userinfo.txt) in the kartat directory. User names and passwords must be at least five characters. If the file does not exist then it is created the first time that anyone tries to log in. The file can be deleted at any time if you have the necessary privileges. This would normally be via an FTP account. There is no ability to reset or retrieve passwords (other than by deleting the user file), and only one user can be created.

# Accessing manager functionality
The login page can be accessed by adding "?manage" to the normal web address (e.g. http://www.club.routegadget.co/uk/rg2?manage).

Once you have logged in you will have access to three tabs:

1. Add event
2. Edit event
3. Add map

# Add event
Supported formats:
* Results file: Sportident CSV file, or any other CSV file that meets the [BOF results file requirements] (http://www.britishorienteering.org.uk/images/uploaded/downloads/events_results_submission_file_specification.pdf). RG2 will automatically detect if you are using commas or semicolons as the separator. If you are using [Autodownload] (http://www.sportident.co.uk/autodownload/) then you need to generate the file using the "Export OE splits" option.
* Results file: IOF XML 2.0.3 and IOF XML 3.0. These may still not import corectly in all cases since there seems to be quite a lot of variation in how incomplete results are represented.
* Course file: IOF XML 2.0.3 (tested from [OCAD] (https://www.ocad.com/en/), [Condes] (http://www.condes.net/)and [Purple Pen] (http://purplepen.golde.org/)) and IOF XML 3.0 (tested from OCAD).

If you hae a georeferenced map and course file (IOF XML 3.0) then the controls will be automatically aligned when you import them.

# Edit event
Select the required event in the dropdown.

The available options are then:
* Edit event details
* Delete route
* Delete event.

# Add map
This currently only supports JPG files.

If the map is georeferenced then it is possible to read in the associated world file. This will allow alignment of courses and GPS files. The world file can be created as part of the OCAD export to JPG. A JGW file will be created in the same directory as the JPG file. Other methods are possible.

You need to specify the co-ordinate system used when producing the map. At present the only supported format is the UK National Grid.