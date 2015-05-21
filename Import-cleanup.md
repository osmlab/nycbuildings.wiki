The NYC address import into OSM consisted of a set of [outdated addresses](https://github.com/osmlab/nycbuildings/issues/116) which requires manual cleanup.

#### How to cleanup
The addresses which had the special_code `A` or `B` were mostly outdated, but were partly imported in error. To fix this, every address from this set needs to be examined and the `addr:housenumber` and `addr:street` tags need to be removed.
