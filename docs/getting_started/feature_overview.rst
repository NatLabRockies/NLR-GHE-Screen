Overview of the Features
========================
This page gives an overview of the different features in the program and their purposes / what they do.

GHE Site Screening
-----------------
The GHE site screening procedure is designed to aggregate, parse, and compile information pertaining to possible GHE installation
sites in user-defined urban areas. These sites include green spaces, parking lots, and water bodies. This information is gathered
from the OpenStreetMap database. Additionally, this procedure gathers information about possible waste heat sources in the same area, 
using the same database. Overall, this procedure creates a curated dataset of identified GHE locations. 

See the :doc:`GHE Site Screening <../features/ghe_features/index>` page for more information about the functions involved in the 
screening procedure. 

See the :doc:`GHE Procedure Execution <../features/ghe_features/execution>` page for information about how to execute the GHE installation site screening process

Thermal Network Clustering
--------------------------
The thermal energy network clustering procedure is designed to identify optimal clusters of buildings that should be included in an 
urban thermal network. Through this process, data on all buildings in the same user-defined area as the GHE site screening are gathered
from ORNL USA Structures and Overture Maps databases. Using this data, a thermal load profile for each building is constructed using data 
from both NLR ComStock and ResStock databases. These thermal load profiles are then passed through a mixed-integer linear programming (MILP)
optimization function that selects the optimal subset of buildings to be included in the thermal energy network. 

See the :doc:`Thermal Network Clustering <../features/clustering_features/index>` page for more information about the functions involved in the 
clustering procedure. 

See the :doc:`Thermal Network Clustering Workflow <../features/clustering_features/cluster_workflow>` page to get more information about the Python notebook that goes through the entire clustering
process. 

Land Cross Validation
--------------------
To ensure the accuracy of the data provided by OpenStreetMap relating to the size and location of various kinds of greenspaces and water bodies, a cross-validation 
workflow was created. The user can utilize these methods to run analytical and visual checks on the results of the GHE site screening process. 

See the :doc:`Space Cross Validation <../features/cross_validation_features/index>` page for more information about this process

Visualization notebooks
----------------------
There is a large variety of data involved in the entire GHE site screening / thermal network clustering process. Therefore, these Python notebooks were created
to allow the user to better visualize that data and understand its structure, contents, and how it's involved in the overall processes. 

See the :doc:`Process Visualization Notebooks <../visuals/index>` page for more information pertaining to what these different notebooks visualize and how to use them. 