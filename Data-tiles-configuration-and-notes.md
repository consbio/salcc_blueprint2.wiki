Goal: create a few mbtiles files that have encoded data that can be used for the pixel-level identify feature.  

The core idea is that multiple categorical datasets are encoded into a single tileset using an encoding algorithm and description, and the frontend reads those data and encoding description to decode them.  Currently, the plan is to decode pixel-by-pixel in Leaflet.

In order to optimize the tilesets, they should be split out by major geographic area: marine vs inland.

For a given set of inputs, find the outer data window (union of `rasterio.windows.get_data_window()` for each).  Read out this subset, then encode.