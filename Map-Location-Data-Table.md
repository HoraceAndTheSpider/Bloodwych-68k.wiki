Stored as two bytes (word) per map-location; AB CD

Value for D represents one of the following map types:

          0 - Spaces
          1 - Stone Walls
          2 - Wooden Walls
          3 - Misc.
          4 - Stairs
          5 - Metal Doors
          6 - Pads, Triggers & Holes
          7 - Magic Locations

C is usually used for "generic" detail (such as N/E/S/W rotation) for wall-types which fill the space.
For map-data which is not "occupied" (e.g wood walls, trigger pads etc) , a more generic system is used for C which defines any other occupancy in that location. This can be found in the sub-section regarding 'Spaces'.

 AB are used to define the detail of the map-data. This would be such as, colours of gems used, types of doors and locks etc. 