### Version 1.4.3 - 21/06/2017
- Improved sharing functionality
    - Added share dialog box upon saving of route that highlights link to course and route
    - Added ability to share course and route to Twitter and Facebook
    - Added share button in results list for routes drawn locally
    - Added links to Maprunner Twitter and Facebook
- Runner distance displayed on replay
    - During replay animation, the current cumulative distance is displayed on the name label
    - Represented in pixels (px) for non-georeferenced events, metres (m) for those that are georeferenced
- Bug fixes
    - Fixed course mapping for events with no results
    - Fixed encoding of title bar

### Version 1.4.2 - 03/06/2017
- Fixed drawing routes with missing controls
    - Routes can be saved even if you didn't visit every control on the course
    - GPS autofit now works properly with missing splits
- **Manager** - Allow mapping of classes to courses
    - Results lists by class are now supported
- Bug fixes
    - Fixed encoding of names in draw tab

### Version 1.4.1 - 21/05/2017
- Minor changes
    - Upgraded to jQuery 3.2.1
    - **Manager** - Ignore blank rows in CSV results files
- Bug fixes
    - Fixed back/forward functionality
    - Fixed route link so routes are now always static

### Version 1.4.0 - 22/04/2017
- Added ability to search for events and results
- **Manager** - Added file size warning on oversized map upload
    - [[See here|Map-files]] for information on uploading maps
- Minor changes
    - Added support for SplitsBrowser 3.4.1
    - Title bar changed to event name
    - API cleanup
- Bug fixes
    - Fixed French translation encoding issues
    - **Manager** - Fixed tab change on event update issue

### Version 1.3.4 - 18/02/2017
- Added Russian translation

### Version 1.3.3 - 02/02/2017
- Minor changes
    - Tidied up delete functionality
    - Added enhanced favicon support
    - Added support for SSL

### Version 1.3.2 - 14/12/2016
- Minor changes
    - Redesigned information dialog
    - Developer side cleanup

### Version 1.3.1 - 26/11/2016
- Added ability to delete drawn route
    - Dustbin icon appears next to locally drawn routes in results list
    - Last 10 routes can be deleted
- Enhanced language support
    - Includes Portuguese (Brazilian) translation
- Bug fixes
    - Fixed deleting event with no results
    - Fixed incorrect results tab opening when accessed automatically

### Version 1.3.0 - 19/09/2016
- **Manager** - Added ability to make event read-only
    - Lock icon appears in title bar
    - Draw tab is disabled meaning no routes can be added
- Minor changes
    - Enhanced replay UI layout and added time multiplier
    - Developer side cleanup
- Bug fixes
    - Fixed SplitsBrowser apostrophe bug

### Version 1.2.9 - 04/09/2016
- Minor changes
    - Added POTOC
    - Fixed display of bugged GPS files (lat 0, long 0)
    - Developer side cleanup
- Bug fixes
    - Fixed bug with language not changing correctly

### Version 1.2.8 - 09/07/2016
- Added Italian and Japanese translations
- Bug fixes
    - Fixed 'rotate left' translation
    - Fixed default comment handling