Welcome to the New York City Building Import page.

## Script Bugs

## Cleanup Process
#### Why Cleanup
Cleanup is necessary because the import started with unforeseen problems with how the source data was applied to OSM. This usually means the conversion script has to be modified to fix the problem and the source data has to be reprocessed. Data that was imported before a fix would then have to be cleaned up and have the fix applied.

### 

## Import Procedure
- Create a dedicated user account for the import (different from your personal account)
 - `<username>_nycbuildings`
- Select an area on the [tasking manager job for this import](http://tasks.openstreetmap.us/job/2).
- Open that area in JOSM
 - [enable Remote Control in preferences](http://josm.openstreetmap.de/wiki/Help/Preferences/RemoteControl) and make sure "Download objects to new layer" is checked, [screenshot](http://cl.ly/image/0n291j3c1p2x/Screen%20Shot%202013-10-08%20at%202.59.17%20PM.png)
- Review that area and resolve any problems

## Future Corrections
####School buildings
- Buildings inside of schools should be tagged as `building=school`
- They should not be tagged `amenity=school`
- If possible outline the school boundary and tag that as `amenity=school`

## Common Occurrences
####Double Addresses
- A similar address with different street names in the same area
- Action: keep the address that correlates with the TIGER street immediately nearby
- previous discussions:
 - https://github.com/osmlab/nycbuildings/issues/54
 - https://github.com/osmlab/nycbuildings/issues/37
 - https://github.com/osmlab/nycbuildings/issues/75

## Community