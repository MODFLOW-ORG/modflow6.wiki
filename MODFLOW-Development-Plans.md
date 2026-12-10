# Tentative MODFLOW 6 Development Plans

## MODFLOW 6.9.0
* Stranded Mass above the water table in GWT 
* Ultimate TVD
* Backward particle tracking
* IDOMAIN subsetting in transport and particle tracking models

## MODFLOW 6.10.0
* SWI
* Transient Active Cells (TAC) initially GWF only
* Particle tracking across models

## MODFLOW 6.11.0
* Richard's Flow formulation for Node-Property Flow (NPF) Package

## MODFLOW 6.12.0
* Channel Flow Model
* Overland Flow Model
* Process-Based Stream Temperature Model

## Miscellaneous Ongoing Efforts
* Creating packages from memory using the API
* Conductance recalculation as needed for API
* Condense advanced package functionality into parent class

## Requested New Model Types
* Watershed Model
* Linear Network Flow Model

## Requested Features
* XT3D by connection
* Save state mechanism
* Transport and CSUB compatibility [#1101](https://github.com/MODFLOW-USGS/modflow6/issues/1101)
* Allow GWT IDOMAIN to be different from GWF IDOMAIN [#1129](https://github.com/MODFLOW-USGS/modflow6/issues/1129)
* Add lag time to Water Mover [#1170](https://github.com/MODFLOW-USGS/modflow6/issues/1070). Consider adding rudimentary options to MVT/MVE that would alter concentrations/temperatures of water passing through the MVR [#1314](https://github.com/MODFLOW-ORG/modflow6/discussions/1314), [#2552](https://github.com/MODFLOW-ORG/modflow6/discussions/2552)
* Add observation utility for GWT SSM Package [#1014](https://github.com/MODFLOW-USGS/modflow6/issues/1014), [#1120](https://github.com/MODFLOW-USGS/modflow6/issues/1020)
* Allow solver settings to change by stress period [#589](https://github.com/MODFLOW-USGS/modflow6/issues/589), [#1001](https://github.com/MODFLOW-USGS/modflow6/issues/1001)
* Allow Initial Conditions (IC) Package to optionally read heads for subsequent periods [#826](https://github.com/MODFLOW-USGS/modflow6/issues/826)
* Steady state option for solute transport [#799](https://github.com/MODFLOW-USGS/modflow6/issues/799)
* Alternative input format for MAW, SFR, LAK, UZF [#548](https://github.com/MODFLOW-USGS/modflow6/issues/548)
* Support multiple `OPEN/CLOSE` statements within a `PERIODDATA` input block [#2026](https://github.com/MODFLOW-USGS/modflow6/discussions/2026)
* Support for models with GWT-GWT exchanges for (parallel) runs where GWF flow are read from file [#2490](https://github.com/MODFLOW-ORG/modflow6/issues/2490)

