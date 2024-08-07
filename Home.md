# GRDC SGR Trials data validation program
A python-based set of packages to facilitate research within the GRDC 'Enterprise choice and sequence strategies that drive sustainable and profitable southern Australian farming systems' project. This repo includes, initially, data upload, data validation and data organisation modules and will grow to include related analysis routines. 

## Included packages
There are four main included packages currently:
* sgr_data - this provides for data upload, validation and organisation functionality
* sgr_gross_margin - providing for calculation of gross margins based on field trial data
* sgr_modelling - a set of modelling routines used to generate key outputs of the project
* sgr_analysis - a set of reporting and analysis routines that provide key user interactions with the other functions in this package

## Usage and development
This program is designed to allow for programmatic data validation for field trials data generated within the SGR trials project. The codeset has been developed to allow for broadening of application to other plot-trial data creation programs in the future. It also provides for aggregation programs that will allow users to select aggregation strategies on the basis of a range of common characteristics of plot trials (e.g. replicates, sites, regions, seasons, etc.). 

## Future intentions
We intend this program to facilitate a comprehensive shift in how crop trials data is recorded, processed, validated and made available to stakeholders, researchers and the public. Specific intentions include:
* Establishment of this program as the basic standard for crop field trial data collection
* Wrapping of this set of tools within API endpoints to provide for web-based upload and for programmatic access points to validated datasets
* Linkage to a database program as the size of the data holdings grows in complexity and size (currently it is perfectly sufficient to hold these on-file as dataframes)
* Providing for dashboard data upload and data visualisation functionality
* Promoting programmatic treatment of data and facilitating adoption of best-practice data recording approaches

## This wiki
This wiki provides for detailed overview of the programs and structure of the 'crop field trials data validation' codeset associated with this repo/wiki. 
