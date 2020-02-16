Photos-Renamer will rename photos (or any files!) to match a different format.

Target format = Base filename YYYY-MM-DD HH-MM-SS_XX.ext where:
* YYYY-MM-DD = year, month, day
* HH-MM-SS = hour, minute, second
* _XX = optional two digit numeric addition to ensure that all photos have unique names
* ext = extension

Base filename is specified when running the program

YYYY-MM-DD HH-MM-SS are extracted from the existing filename

ext is unchanged from the existing filename

Source filenames can be in the following formats:
* YYYY-MM-DD HH.MM.SS.ext
* IMG_YYYYMMDD_HHMMSS.ext

Command line is:
photo-renamer BASE OFFSET
where:
* BASE is the base filename, in quotes if necessary
* OFFSET is an optional offset to correct different time formats (e.g. camera UTC vs phone local time)