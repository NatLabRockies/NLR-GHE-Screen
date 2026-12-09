OpenTopography
==============
Open Topography is an online database that provides access to high resolution topographic data, such as lidar, radar, and 
photogammetry. Additionally, it provides web API tools that allow users to process and visualize that data. It is funded by the 
US National Science Foundation (NSF). For more information about the kinds of data that that Open Topography provides and how to access
it, reference the `Open Topography <https://opentopography.org/>`_ page. 

See the :doc:`Open Topography API <../features/api/otp_api>` page for more information about how the API queries are structured and handled by the program. 

Usage
-----
This database is used to compile the elevation data within a user defined boundary. It is then overlayed with the compiled
OpenStreetMap greenspace and parking lot space geometries to rule out any locations that may be located on a incline gradient
above a certain threshold that would make GHE installation difficult. 

This program utilizes the `NASA SRTMGL1 <https://portal.opentopography.org/dataCatalog?search=srtm&group=global/>`_ raster dataset to compile these 
elevation profiles. This is a global digital elevation model (DEM) with roughly 30-meter (1 arc-second) resolution that is managed and distributed by NASA. 
You can reference more information about hte dataset itself here: `NASA <https://www.earthdata.nasa.gov/data/catalog/lpcloud-srtmgl1-003/>`_

Lisence
-------
OpenTopography APIs are free of all copyright restrictions and made fully and freely available for both non-commercial and commercial uses