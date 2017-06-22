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