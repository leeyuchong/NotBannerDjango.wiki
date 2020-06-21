## Overview
The files update_numbers.py and update_desc.py are used to populate the courses database as specified in the Courses model. These files can be found in `CourseBrowser/management/commands`. The former parses information from the Schedule of Classes and extracts the bulk of the course information like the course code, number of available seats and the time. The latter parses data from the course catalogue and extracts the course description. 

## Populating the database
To populate the database, run the following commands in the root of the app:

`python manage.py update_numbers`

`python manage.py update_desc`

If the database is populated for the first time, `update_numbers.py` should always be run before `update_desc.py`. This is because the `update_desc.py` script matches the descriptions to courses that already exist in the database. This workflow reflects the fact that the courses in the schedule of classes which `update_numbers.py` draws from is a subset of the course catalogue. 

## Other information
The same update_numbers.py script can be used during both pre-reg phase 1 and 2 even though pre-reg phase 1 has the requests and course limits columns while phase 2 does not. 
