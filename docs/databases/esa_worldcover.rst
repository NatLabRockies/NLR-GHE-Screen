ESA WorldCover
==============
ESA WorldCover is a freely accessible global land cover dataset produced by the European Space Agency (ESA). It provides
a 10-meter spatial resolution raster dataset that covers the globe. It classifies those 10-meter areas on the Earth's surface 
into 11 distinct land cover classes according to what kind of land cover predominates those areas. These classes are: tree cover,
shrubland, grassland, cropland, bare / spare vegetation, snow and ice, water bodies, wetland, mangroves, moss and lichen, and built-up. 
For more information about the dataset, reference the `ESA WorldCover <https://esa-worldcover.org/en/>_` page. 

Usage
-----
This data is used in the land cross-validation process to ensure the accuracy of the green space and water body gathered from OpenStreetMap
as part of the GHE site screening process. See the :doc:`Land Cross Validation <../features/cross_validation_features/index>` page for 
more information about how the data is used in the cross-validation process. 

The data is gathered directly from a URL endpoint without the use of an intermediate API. The data is organized into 'tiles', and so 
the program must calculate all of the raster tiles that are within the boundary of a user-defined urban area. Then, for each of those tiles
there is a distinct ESA WorldCover URL endpoint, which the program the directly queries. The raster data is saved in a .tif
file in the /src/imports/worldcover_clip.tif file. This file is recompiled every time the cross-validation procedure
is executed. 

License
-------
ESA WorldCover is free for use under the Creative Commons Attribution License. Therefore, there is no restriction for research 
purposes, provided that proper attribution is given.