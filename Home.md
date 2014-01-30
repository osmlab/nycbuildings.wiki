## Cleanup Process
#### Why Cleanup
Cleanup is necessary because the import started with unforeseen problems with how the source data was applied to OSM. This usually means the conversion script has to be modified to fix the problem and the source data has to be reprocessed. Data that was imported before a fix would then have to be cleaned up and have the fix applied.


## Import Procedure
- Create a dedicated user account for the import (different from your personal account)
 - `<username>_nycbuildings`
- Select an area on the [tasking manager job](http://tasks.openstreetmap.us/job/2).
- Open that area in JOSM
 - [enable Remote Control in preferences](http://josm.openstreetmap.de/wiki/Help/Preferences/RemoteControl) and make sure "Download objects to new layer" is checked, [screenshot](http://cl.ly/image/0n291j3c1p2x/Screen%20Shot%202013-10-08%20at%202.59.17%20PM.png)
- Review that area and resolve any problems

####Validating
To validate a layer:
- Make sure the right layer is selected (green check mark in the layer box)
- Enable the "Validation results" window (Window menu) and run validation by clicking "Validate" in the Validation results window.
- Make sure nothing is selected when running validation or else only the selected elements will be validated.

#### Merging
The upload process is fairly straightforward, the most complex part is resolving conflicts between existing data and to-be-imported data: there are plenty of existing buildings in the New York City OSM map. Where they conflict with new data, a decision needs to be made. Here are a couple of simple rules to aid this decision:
- Keep the best data
 - A priori, there is not a preferred dataset. Compare building footprint quality and decide on a case by case basis, keeping the better dataset. In doubt, keep the OSM data.
- Do not toss attribute data
 - In case you decide to toss existing OSM data, do not toss existing attribute data, but copy it to new geometries.
- Resolve preexisting conflicts
 - In case you run into preexisting conflicts that might not have to do anything with building or address manipulation, resolve them before uploading.

## Common issues
####School buildings
- Buildings inside of schools should be tagged as `building=school`
- They should not be tagged `amenity=school`
- If possible outline the school boundary and tag that as `amenity=school`

####Double Addresses
- A similar address with different street names in the same area
- Action: keep both addresses
- previous discussions:
 - https://github.com/osmlab/nycbuildings/issues/54
 - https://github.com/osmlab/nycbuildings/issues/37
 - https://github.com/osmlab/nycbuildings/issues/75

####Crossing Buildings
Validating new buildings and addresses, you will find many "Crossing Buildings" errors. They are easy to fix:
- Right click on validation error, select "Zoom to problem"
- Make sure no buildings overlap. Most errors occur when a building corner sits just inside a neighboring building. In these cases just join the corner to the building wall by selecting the node on the building corner and selecting "Join node to way" from the "Tools" menu
- Checking against imagery
- Use good judgement in fixing misalignments. Note that likely, if buildings don't align with imagery, the buildings are correct. Especially the higher resolution imagery tends to suffer from misalignment.
- When in doubt, don't upload but report the task in question on http://github.com/osmlab/nycbuildings/issues

## Community

##Questions?
- Please open a ticket on https://github.com/osmlab/nycbuildings/issues, and add a screenshot if possible.