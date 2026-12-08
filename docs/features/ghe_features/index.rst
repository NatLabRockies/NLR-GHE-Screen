GHE Site Screening
=============
This page documents the scripts responsible for for the GHE site installation screening process. These scripts
handle the parsing, filtering, and exporting of the GHE installation site data. The entire workflow procedure is executed
through the :doc:`Main Execution <./cli/main_file>` file. 

See the :doc:`GHE Site Screening Execution <execution>` page for how to execute the main program workflow. 

.. toctree::
    :maxdepth: 1
    :caption: Main CLI

    cli/parse_args
    cli/main_file

.. toctree::
    :maxdepth: 1
    :caption: GeoJSON Validation

    geojson/validate_geojson

.. toctree::
    :maxdepth: 1
    :caption: Data Processing

    processing/elevation_categorization
    processing/geometry_manipulation
    processing/ms_cross_validation