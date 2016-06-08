## Plan Duration

Take race date and subtract start date to determine number of weeks

* Weeks will start on whichever day the user chooses in "Week Start" option
* Round weeks up to encompass plan start day

**MVP**
* Start weeks on Saturday

**TODO**
* Min number of weeks
* Potentially a max number of weeks

## Peak Mileage

Given race distance, determine max mileage

**MVP**
* Peak mileage is 42.2 km

**TODO**
* Peak mileage is 60 km if race is > 100 mi
* 42.2 km if race is 50 mi to 100 mi
* 38 km if race is Marathon to 50 mi
* Peak mileage may be reduced if runner is really inexperienced

## Mileage Progression

Starting at Peak mileage at `taper_length` out from race day, calculate backwards
from Peak to determine starting mileage.

Mileage progression should be 3 weeks steady, 1 week rest, then a significant bump up for the next set of three weeks of steady running. This is the "Daniels' Progression" model.

**MVP**
* Force Daniels Progression
* Ignore current fitness (current long run distance)
* Assume 3 week taper

**TODO**
* User decides taper (2 or 3 weeks)
* User chooses progression (10% rule or Daniel's)
* Adjust progression based on current fitness (or error out if too aggressive)

