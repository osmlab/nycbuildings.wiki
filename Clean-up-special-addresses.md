The NYC address import included of a set of [outdated special addresses](https://github.com/osmlab/nycbuildings/issues/116). Their accuracy is very varied, so mid way through the import we decided to drop them from the import. The special addresses that were imported before they were dropped need manual cleanup.

#### How to cleanup
The addresses which had the special_code `A` or `B` were mostly outdated, but were partly imported in error. To fix this, every address from this set needs to be examined and the `addr:housenumber` and `addr:street` tags need to be removed.

**Step 1: Pick an area**
The wrong addresses have been grouped into clusters of not more than 20 items. Pick an area to work on from the [cleanup ticket](https://github.com/osmlab/nycbuildings/issues/141) to load the address objects requiring cleanup into JOSM

**Step 2: Add imagery**
Add these two custom tms imagery layers into JOSM for easy identification of the objects requiring cleanup.
- NYC A Addresses `https://{switch:a,b,c}.tiles.mapbox.com/v4/ruben.b62d31b1/{z}/{x}/{y}.png?access_token=pk.eyJ1IjoicnViZW4iLCJhIjoiYlBrdkpRWSJ9.JgDDxJkvDn3us36aGzR6vg`
- NYC B Addresses `https://{switch:a,b,c}.tiles.mapbox.com/v4/ruben.61efb1aa/{z}/{x}/{y}.png?access_token=pk.eyJ1IjoicnViZW4iLCJhIjoiYlBrdkpRWSJ9.JgDDxJkvDn3us36aGzR6vg`

**Step 3: Check object history**
Before making any corrections, check the object history to confirm no other users have made any corrections/update to the address object. If there have been changes since the import, do not make any further changes and move to the next object.

**Step 4: Remove housenumber and street**
If the objects have not been modified, make the following corrections:
- Delete `addr:housenumber` 
- Delete `addr:street` 

**Step 5: Update the ticket**
Once you have cleaned up the addresses in the area, check the area from the list in your ticket