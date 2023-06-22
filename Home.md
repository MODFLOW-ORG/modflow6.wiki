# Tentative MODFLOW 6 Development Plans
Last updated June 22, 2022

## MODFLOW 6.4.2 (June 2023)
* Bug fixes
* Alpha release of parallelization of multiple coupled models using the Message Passing Interface (MPI)

## MODFLOW 6.5.0 (August 2023)
* Groundwater Heat Transport Model
* Particle Tracking (PRT) Model for structured and unstructured grids

## Requested Features
* XT3D by connection
* Transport and CSUB compatibility [#1101](https://github.com/MODFLOW-USGS/modflow6/issues/1101)
* Allow GWT IDOMAIN to be different from GWF IDOMAIN [#1129](https://github.com/MODFLOW-USGS/modflow6/issues/1129)
* Add lag time to Water Mover [#1170](https://github.com/MODFLOW-USGS/modflow6/issues/1070)
* Add observation utility for GWT SSM Package [#1014](https://github.com/MODFLOW-USGS/modflow6/issues/1014), [#1120](https://github.com/MODFLOW-USGS/modflow6/issues/1020)
* Allow solver settings to change by stress period [#1001](https://github.com/MODFLOW-USGS/modflow6/issues/1001)

## Miscellaneous Ongoing Efforts
* Creating packages from memory
* Conductance recalculation as needed
* Condense advanced package functionality into parent class
* Alternative READASARRAYS input for MAW, SFR, LAK, UZF
* Agricultural Demand (AG) Package using API

## Other efforts
* Watershed Model
* Richard's equation
* Linear Network Flow Model
* Save state mechanism
* Revised file input/output
