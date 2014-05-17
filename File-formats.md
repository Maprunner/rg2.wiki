## General
Data files are stored in the kartat directory. File names include _X to indicate association with a specific event ID.

## hajontakanta_X.txt: 
Sequence of controls for score events (and relays when treated as score events). May not always exist. id is the course variant and is an index into ratapisteet_X.txt. For score events this is probably one per runner (although they could be combined). For relays this is one per gaffle.

`id|name|control list`

`45|Score Simon Errington|127_112_125_133_134_124_135_123_117_136_137_118_139_120`

## kartat.txt
Map details.

`id|name|`

## keksi.txt
Cookies. Not used by RG2.

## kilpailijat_X.txt
Results and splits.

## [kisat.txt](https://github.com/Maprunner/rg2/wiki/kisat.txt)
Event details.

`event id|map id|type|name|date|club|level|comment`

`122|119|1|St Albans City Race|2013-04-28|Happy Herts|R|Comments`

## kommentit_X.txt
Comments.

`course id|result id|runner name|?|comment`

`5|115|Simon Errington||Comment text`

## merkinnat_X.txt
Drawn routes

## radat_X.txt
Template for drawing courses

## rastikanta_X.txt
Temporary file that is deleted once event is set up correctly. Can be ignored.

## ratakanta_X.txt
Temporary file that is deleted once event is set up correctly. Can be ignored.

## ratapisteet_X.txt
Control locations for each course. For normal events there is one line per course, indexed by course number. For score events there is one line per result, indexed by variant number.

## sarjakanta_X.txt
Temporary file that is deleted once event is set up correctly. Can be ignored.

## sarjat_X.txt
Course names.

`id|name`

`1|Brown`

##sarjojenkoodit_X.txt
Controls on each course.  May not always exist.

## uspsw.txt
Password for RG1 manager. Not used by RG2, which uses rg2userinfo.txt instead.
