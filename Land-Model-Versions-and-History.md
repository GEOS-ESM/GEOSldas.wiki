### Introduction

`GEOSldas` is the software of the stand-alone land modeling and assimilation components of the Goddard Earth Observing System (GEOS) model.  GEOSldas is a fully ESMF-compliant successor of the legacy `LDASsa` software suite and supports discretizations (tiles) on the lat/lon, EASE, and cube-sphere grids. 

In late 2019, GEOSldas version control transitioned from **CVS** to **Git**. The Git tag v17.8.0  is the close scientific equivalent the LDASsa CVS tag LDASsa_m3-16_6_p2 (used to generate the Version 4 SMAP L4_SM product), it includes model components for Catchment and CatchmentCN.  It also includes assimilation components for Catchment.

### Some History of previous CVS tags

**GEOSldas_m4-17_7** includes model components for Catchment and CatchmentCN.  It also includes assimilation components for Catchment.  The science version is the equivalent of the reichle-LDASsa_m3-16_6_p1 LDASsa tag (used to generate the Version 4 SMAP L4_SM product).  New configuration parameters (LAND_PARAMS) replace the LAND_UPD compiler flag.

**GEOSldas_m4-17_6** is a model-only tag that matches the science version of the LDASsa tag reichle-LDASsa_m3-16_6.  The execution time for the cube-sphere grid is improved through better load balancing.  The tag includes some assimilation components but these are notworking, and it also does not work with CatchmentCN.

**GEOSldas_m4-17_0** is the first ever stable GEOSldas tag.  It includes only the land model (and ensemble perturbations).  The assimilation components do not work!  The tag combines a new CVS module (“m4”) with a new science version of the Catchment model (“17_0”; see section “Land Model Versions” on this page).  Both Catchment and CatchmentCN are supported, as is the snow impurity module (GOSWIM).

** More information on current tags **
```script
https://github.com/GEOS-ESM/GEOSldas/tags
```
### Catchment model version
Beginning with **GEOSldas_m4-17_7**,  the Catchment model version can be selected through the LAND_PARAMS input parameter. Current options are:

**Icarus**      : Current DEFAULT for the Icarus AGCM (Scientifically close to MERRA-2)
**V24_C05**     : DEFAULT for GEOSldas_m4-17_0
**NRv7.2**      : Current DEFAULT since GEOSldas_m4-17_6

The `SMAP NRv7.2` version of the Catchment model is the current default. The **Icarus** option is similar but not identical to the **MERRA-2** version of the Catchment model.

### Boundary conditions (bcs):
There are new bcs to go with the “NRv7.2” version of the Catchment model ([see Surface meteorological forcing and boundary conditions](https://github.com/GEOS-ESM/GEOSldas/blob/main/doc/README.metforcing_and_bcs.md)).
```script
/discover/nobackup/ltakacs/bcs/Icarus-NLv3/
/discover/nobackup/ltakacs/bcs/Icarus-NLv2/
/discover/nobackup/ltakacs/bcs/Icarus-NL/
```
The **NL** bcs were used for generating NRv7.2 output and are used in the Version 4 SMAP L4_SM system.  The **NLv2** bcs are used by default in GEOSldas_m4-17_7 and include a minor patch that addresses the spatial inter- and extrapolation of the vegetation greenness fraction and the vis/nir diffuse albedo parameters.  Specifically, in the **NL** version these parameters were poorly defined for tiles that are land in Globcover2009 but not land according to GLCCv2.0, for which the greenness and vis/nir diffuse parameters were available.  

GEOSldas can also be run with older versions of the bcs.  Note, however, that GEOSldas requires some bcs files (NDVI and vegdyn) that did not exist in earlier bcs versions.  The following bcs:
```script
/discover/nobackup/ltakacs/bcs/Ganymed-4_0/Ganymed-4_0_MERRA-2/
/discover/nobackup/projects/gmao/ssd/land/l_data/geos5/bcs/CLSM_params/mkCatchParam_SMAP_L4SM_v001
/discover/nobackup/projects/gmao/ssd/land/l_data/geos5/bcs/CLSM_params/mkCatchParam_SMAP_L4SM_v002 
```
were patched to work with GEOSldas (and still work with LDASsa). Request can be sent to GEOSldas group and someone will assist you if you neeed some of the older bcs directories to work. 
