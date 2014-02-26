*Documentation for importing NYC buildings and addresses to OpenStreetMap via the [OSM US Tasking Manager Job #2](http://tasks.openstreetmap.us/job/2)*

## Participating

You are welcome to participate in the import, [please apply by opening an issue on the issue queue](https://github.com/osmlab/nycbuildings/issues/new). We will get in touch and give you an introduction.

Accounts currently registered for participation:

- ingalls_nycbuildings
- emacsen_nycbuildings
- ebrelsford_nycbuildings
- LizBarry_nycbuildings
- Rub21_nycbuildings
- ediyes_nycbuildings
- lxbarth_nycbuildings

## Requirements

- Registered for participation (see above)
- **Personal import account, separate from your regular account**. Create a new account for this import following the pattern `<username>_nycbuildings`
- [JOSM](http://josm.openstreetmap.de/)
- [enable Remote Control in preferences](http://josm.openstreetmap.de/wiki/Help/Preferences/RemoteControl) **and** make sure "Download objects to new layer" is checked (screenshot)

*Screenshot: Enable and configure RemoteControl*

![](http://cl.ly/image/0n291j3c1p2x/Screen%20Shot%202013-10-08%20at%202.59.17%20PM.png)

## Import Procedure
- Create a dedicated user account for the import (different from your personal account)
 - `<username>_nycbuildings`
- In the [tasking manager](http://tasks.openstreetmap.us/job/2), click on the task tab and claim a task on the map by clicking on an area you'd like to work in
- Click the "JOSM" button, this will open the area in JOSM and load up existing OSM data
 - be sure to [enable Remote Control in preferences](http://josm.openstreetmap.de/wiki/Help/Preferences/RemoteControl) and make sure "Download objects to new layer" is checked, [screenshot](http://cl.ly/image/0n291j3c1p2x/Screen%20Shot%202013-10-08%20at%202.59.17%20PM.png)
- Click the ".osm" button, this will open new buildings and address data in a separate layer
- Select the new buildings and addresses layer and validate the layer, fix all issues (more in Common Issues below)
- Copy all geometry from new buildings and addresses layer and paste it into the existing OSM data layer.
- Run validation on the existing OSM data layer that now contains new data, resolve all issues emanating from collisions between existing and new data (see merge rules).
- Do a sanity check on data: do buildings register with imagery? Do addresses correspond to adjacent roads? (more on imagery below)
- Merge POI information from nodes to corresponding building ways where there a POI clearly corresponds to a building. This is a clear case most often with schools and churches. When in doubt, leave the POI where it is.
- Upload data to OSM
- Go back to the Tasking Manager and mark the task as done (but not as validated)

####Validating
To validate a layer:
- Make sure the right layer is selected (green check mark in the layer box)
- Enable the "Validation results" window (Window menu) and run validation by clicking "Validate" in the Validation results window.
- Make sure nothing is selected when running validation or else only the selected elements will be validated.

#### Merge rules

The upload process is fairly straightforward, the most complex part is resolving conflicts between existing data and to-be-imported data: there are plenty of existing buildings in the New York City OSM map. Where they conflict with new data, a decision needs to be made. Here are a couple of simple rules to aid this decision:
- Keep the best data
 - A priori, there is not a preferred dataset. Compare building footprint quality and decide on a case by case basis, keeping the better dataset. In doubt, keep the OSM data.
- Do not toss attribute data
 - In case you decide to toss existing OSM data, do not toss existing attribute data, but copy it to new geometries.
- Resolve pre-existing conflicts
 - In case you run into pre-existing conflicts that might not have to do anything with building or address manipulation, resolve them before uploading.
- Merge existing POI data into buildings

## Common issues

#### Existing POIs

Where possible, merge those POIs into building outlines or place them into the corresponding building outline if a merge is not appropriate.

*Note:* There are many POIs from a previous GNIS import in the NYC map. In many cases the GNIS imported location is off by multiple houses or even blocks from the actual location. If uncertain, do not modify the GNIS imported POI. You can recognize GNIS imported POIs by their tags with `gnis:` prefixes.

####School buildings
- Buildings that are school buildings should be tagged as `building=school`
- Buildings must never be tagged `amenity=school`
- If possible, outline the school boundary and tag that as `amenity=school`

####Double Addresses
- If a building has two addresses for a single building with only a different street name check the streets in the surrounding area. If one of the streets is nearby and from TIGER data, use the TIGER data name.
- previous discussions:
 - https://github.com/osmlab/nycbuildings/issues/54
 - https://github.com/osmlab/nycbuildings/issues/37
 - https://github.com/osmlab/nycbuildings/issues/75

####Address not matching street name
- If an address is not matching a street name, do not upload data, and file an issue on https://github.com/osmlab/nycbuildings/issues/

Previous discussion https://github.com/osmlab/nycbuildings/issues/80

####Duplicate nodes

Wherever you find duplicate nodes - in original uploads or in validation - simply merge them.

![](http://cl.ly/image/0z310C1E1z1W/Screen%20Shot%202014-02-25%20at%2010.52.32%20PM.png)

####Aligning areas like landuse, parking lots and parks

Where existing landuse or similar areas like parks do not align with buildings, make them align if you can make an educated assumption based on imagery and type of area.

For instance, in this example the `landuse=commercial` zone intersects in an erratic way with building outlines, it should be aligned to follow building outlines.

![](http://cl.ly/image/2y3W0Q3U280u/Screen%20Shot%202014-02-25%20at%2010.57.00%20PM.png)

In this other example parking lots are overlapping with buildings. This is usually easy and quick to fix with the help of satellite imagery.

![](http://cl.ly/image/1d3D3G083Y18/Screen%20Shot%202014-02-26%20at%2010.24.54%20AM.png)

####Crowded addresses

Where you encounter crowded clusters of address nodes, space them out so that they are easier to manipulate for individuals in iD or JOSM. Place them in the vicinity of the corresponding road where it makes sense.

Previous discussion https://github.com/osmlab/nycbuildings/issues/43

####Crossing Buildings
Validating new buildings and addresses, you will find many "Crossing Buildings" errors. They are easy to fix:
- Right click on validation error, select "Zoom to problem"
- Make sure no buildings overlap. Most errors occur when a building corner sits just inside a neighboring building. In these cases just join the corner to the building wall by selecting the node on the building corner and selecting "Join node to way" from the "Tools" menu
- Checking against imagery
- Use good judgement in fixing misalignments. Note that likely, if buildings don't align with imagery, the buildings are correct. Especially the higher resolution imagery tends to suffer from misalignment.
- When in doubt, don't upload but report the task in question on http://github.com/osmlab/nycbuildings/issues

##General Procedure

*If you encounter anything that is not clear how to fix with the data you're about to upload, please stop and file an issue on [http://github.com/osmlab/nycbuildings/issues](http://github.com/osmlab/nycbuildings/issues)*

- [Write good changeset comments](http://wiki.openstreetmap.org/wiki/Good_changeset_comments)
- Write English changeset comments
- If you know something being imported is wrong but don't know how to proceed, don't upload it.
  - If it might be useful, add a note.
- If you see something obviously wrong and it's a simple fix, fix it.
- If you see a simple addition nearby to make the area better, add it.
- If you find a building that is missing an address but everything else around has an address, if it is very obvious to guess what the address is, add that.
- If there are nearby POIs that obviously belong to a building, move them onto the building and merge them if appropriate.
- If you come across addresses that don't match the street they are on, [file an issue](https://github.com/osmlab/nycbuildings/issues) with a link to the area.
- If you find an area where the roads are missing, check the TIGER street layer, if it's there add it.
  - If the street is also not in TIGER, [file an issue](https://github.com/osmlab/nycbuildings/issues) with a link to the area.
- If you have to split a building, you should remove the DOITT tag.

##Questions?
- Please open a ticket on https://github.com/osmlab/nycbuildings/issues, and add a screenshot and a link to the area if possible.