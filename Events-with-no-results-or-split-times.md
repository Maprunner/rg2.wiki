You can set up Routegadget even if you do not have a results file or split times. This is typical for small informal events such as street score events, which normally only have a single course. If you need to support more than one course you would need to set up an event per course.

## Simple method

See an [example of this type of event set-up](http://www.happyherts.routegadget.co.uk/rg2/#171).

1. Create a map file which shows the start, finish and all of the controls.

2. For results tick the "No results file" box.

3. For courses select the "Draw course" button. Click once at the start and once at the finish. Enter a course name and then select "Create Event".

Users can now select the Draw tab and enter their name and time before drawing their route.

## Enhanced method

See an [example of this type of event set-up](http://www.happyherts.routegadget.co.uk/rg2/#238).

With a bit more effort it is possible to create your own results file and upload it. This can be done in a text editor, or in Excel and then exported as a CSV file. The event set-up is as for the simple method, but uses the results file at step 2.

Your file should have a header row with field names as shown.It should then have a row per runner with the relevant details. The commas are important since they show blank fields.

* [Example Excel file](http://www.routegadget.co.uk/assets/files/manual-results-file-example.xlsx)
* [Example csv file exported from the Excel file](http://www.routegadget.co.uk/assets/files/manual-results-file-example.csv)

>Database Id,Place,First name,Surname,Club,Start,Time,Classifier,Short,Course,Course controls,Start punch,Control1,Punch1,Control2,Punch2

>1,1,Simon Errington,,HH,19.00,43.34,0,45 minute score,45 minute score,0,19.00,,,,

Set fields as follows:

* Database ID: Any number: just number each row.
* Place: Any number
* First name: Put the full runner name here. (You could split first and surname.)
* Surname: Leave blank. 
* Club: Any text.
* Start: Any valid time. Use actual time if known. Otherwise just set every result to have the same start time.
* Time: Runner's time.
* Classifier: Set this as 0.
* Short: Course name as entered when you set up the event.
* Course: Course name as entered when you set up the event.
* Course controls: Set this as 0.
* Start punch: Any valid time. Use actual time if known. Otherwise just set every result to have the same start time.
* Control1: Leave blank.
* Punch1: Leave blank.
* Control2: Leave blank.
* Punch2: Leave blank.
