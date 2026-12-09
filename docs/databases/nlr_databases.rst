NLR Comstock / Restock
================================
ComStock and ResStock are databases maintained by the National Laboratory of the Rockies (NLR)
They contain detailed simulated building energy usage across the US for residential and commercial buildings
`ComStock <https://comstock.nlr.gov/>`_ models US commercial buildings stock to estimate sub hourly energy consumption and load profiles.
`ResStock <https://resstock.nlr.gov/>`_ models US residential housing stock. 

See the :doc:`Load Profile Processing <../features/clustering_features/load_profile_processing>` page for more information about 
the processes involved in scraping these thermal load profiles. 
 
building-energy-profiles
-----------------------
The `building-energy-profiles <https://github.com/NatLabRockies/building-energy-profiles>`_ package is software maintained by the NLR 
that allows users to easily aggregate buildingload profiles from both ComStock and ResStock. This package is utilized within the program in order to aggregate
scaled building profiles for buildings that are to be clustered. 

For each building, all buildings of the same type in the same state and counties that are within 40%
of the square footage size of the provided building are gathered. From that set of buildings, the thermal load
profile for the median building is returned by the function. If the function cannot find any set of buildings,
the current building is simply skipped over and no load profile is returned. 