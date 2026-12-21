# Station 21 Hydrant Finder

Find fire hydrants near a place, road, postal code or your current location within Station 21's boundary.

- Map tiles: OneMap (Singapore Land Authority).
- Place search: Photon (komoot) with Nominatim fallback, both from OpenStreetMap data. Road names and hydrant IDs are searched locally.
- Hydrant data: `hydrants.json` — `[id, latitude, longitude, location, road]`.
- Routing: OSRM public demo (driving) and FOSSGIS routing.openstreetmap.de (walking).
