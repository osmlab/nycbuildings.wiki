These are issues that are commonly encountered when validating and uploading a set of buildings. Read this before working on the New York City building footprint import and treat this like an FAQ if you are in doubt on how to proceed in a specific case.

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

#### Missing TIGER roads

If you find an area where the roads are missing, check the TIGER street layer, if it's there add it. If the street is also not in TIGER, [file an issue](https://github.com/osmlab/nycbuildings/issues) with a link to the area.

#### Skyways

Separate skyways into their own shapes and tag them as `building=yes` and `layer=1`.

![](http://cl.ly/image/3j2c080W1t1L/Screen%20Shot%202014-03-05%20at%2012.28.18%20PM.png)

![](http://cl.ly/image/1U33311X0U0o/Screen%20Shot%202014-03-05%20at%2012.29.23%20PM.png)

#### Splitting buildings

If you split a building, keep the NYC BIN (doitt:bin) on both polygons.

#### What if an address does not match the street name it is close by?

If you come across addresses that don't match the street they are on, [file an issue](https://github.com/osmlab/nycbuildings/issues) with a link to the area.
