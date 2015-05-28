The NYC address import included of a set of [outdated special addresses](https://github.com/osmlab/nycbuildings/issues/116). Their accuracy is very varied, so mid way through the import we decided to drop them from the import. The special addresses that were imported before they were dropped need manual cleanup.

Specifically the addresses in question here are all addresses with a letter "A" or "B" in the `special_co` column. **NOTE**: this does *not* mean that the address itself contains a letter A or B somewhere. The `special_co` value is simply metadata flagging a special meaning of the address.

For the purpose of this task, we will call these addresses **special A/B addresses**.

#### How to clean up

Every special A/B address needs to be examined and the `addr:housenumber`, `addr:postcode` and `addr:street` tags need to be removed IF the address has not been modified since original import.

**Set up your enviroment**

Add these two custom tms imagery layers into JOSM for easy identification of the objects requiring cleanup.

- NYC A Addresses `https://{switch:a,b,c}.tiles.mapbox.com/v4/ruben.ma4ko888/{z}/{x}/{y}.png?access_token=pk.eyJ1IjoicnViZW4iLCJhIjoiYlBrdkpRWSJ9.JgDDxJkvDn3us36aGzR6vg`

- NYC B Addresses `https://{switch:a,b,c}.tiles.mapbox.com/v4/ruben.ma4lak4o/{z}/{x}/{y}.png?access_token=pk.eyJ1IjoicnViZW4iLCJhIjoiYlBrdkpRWSJ9.JgDDxJkvDn3us36aGzR6vg`

**Step 1: Pick an area**
The wrong addresses have been grouped into clusters of not more than 20 items. Pick an area to work on from the [cleanup ticket](https://github.com/osmlab/nycbuildings/issues/141) to load the address objects requiring cleanup into JOSM, turn on the NYC A and the NYC B imagery layers you configured in the preparatory step.

**Step 2: Check object history**
Before making any corrections, check the object history to confirm no other users have made any corrections/update to the address object. **If there have been changes since the import, do not make any further changes and move to the next object.**

**Step 4: Remove housenumber, postcode and street**
If the objects have not been modified, make the following corrections:
- Delete `addr:housenumber` 
- Delete `addr:street` 
- Delete `addr:postcode` 
- Delete the address node if no other tags remain on the node.

**Step 5: Update the ticket**
Once you have cleaned up the addresses in the area, check the area from the list in your ticket.