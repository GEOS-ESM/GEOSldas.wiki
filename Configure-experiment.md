## Experiment setup

Up-to-date version of ([README.md](https://github.com/GEOS-ESM/GEOSldas/blob/main/README.md)) is on the **develop** branch. In this file you will find steps on how to create `YOUR_expinp.txt` file.

Next step is editing the file.

```
  ./ldas_setup sample –-exeinp> YOUR_exeinp.txt
```
### Required Experiment Information example:

**Experiment Info**
```
EXP_ID                  : merra2_cf180
EXP_DOMAIN              : CF0180x6C_CONUS
NUM_ENSEMBLE            : 1
BEG_DATE                : 20140101 000000
END_DATE                : 20140301 000000
```
**Restart Info**
```
RESTART                 : 0
#RESTART_ID             : SMAP_Nature_v4.1
#RESTART_PATH           : /discover/nobackup/users/MERRA3/SMAP_Nature_v4.1/
#RESTART_DOMAIN         : SMAP_EASEv2_M36_GLOBAL
```
In case of:
```
RESTART : 1
```
Have restarts from:
* a GEOSldas simulation on the same grid and the same or larger domain or
* a global LDASsa simulation on the same grid

Except for `RESTART=1`, SPIN-UP is REQUIRED in almost the cases.

**Meteorological Forcings**
```
MET_TAG              : M2COR_cross
MET_PATH             : /discover/nobackup/projects/gmao/merra/iau/merra_land/MERRA2_land_forcing/
```
**Land Boundary Conditions Directory**
```
BCS_PATH             : /discover/nobackup/ltakacs/bcs/Icarus-NLv3/Icarus-NLv3_EASE/SMAP_EASEv2_M36/
```
**Coupling of LDAS to ADAS (_LADAS_)**
```
LADAS COUPLING      : 0
```
Where:
* 0 means LDAS is not coupled with ADAS (default)
* 1 means LDAS is coupled with ADAS ${ADAS_exp}

**GEOSldas Parameters**

Using Catchment/CatchmentCN offline, DEFAULT is:
```
CATCHMENT_OFFLINE              : 1
```
Choice of land surface model, Catchment is DEFAULT, `LSM_CHOICE : 2 for CatchmentCN model`
```
LSM_CHOICE                     : 1
```
Domain definition:
```
MINLON                         :-180.
MAXLON                         : 180.
MINLAT                         : -90.
MAXLAT                         :  90.
```

```
DYCORE                         : none
FIRST_ENS_ID                   : 0
MAPL_ENABLE_BOOTSTRAP          : YES
VEGDYN_INTERNAL_RESTART_TYPE   : binary
CATCH_INTERNAL_RESTART_TYPE    : pnc4
CATCH_INTERNAL_CHECKPOINT_TYPE : pnc4
SURFLAY                        : 50.0
```
