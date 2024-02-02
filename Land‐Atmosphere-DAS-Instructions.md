The GEOS land-atmosphere data assimilation system (LADAS) is an atmospheric data assimilation system (ADAS) with a weakly-coupled land analysis [(Reichle et al. 2023)](http://doi.org/10.1002/qj.4486). 

This page provides an overview of how to build, set up, and run the LADAS. 

The LADAS comprises the GEOS atmospheric data assimilation system (ADAS) and the GEOS land data assimilation system (LDAS), which are built and set up separately. The overall LADAS workflow is managed by the ADAS scripts. The coupling between the ADAS and the LDAS is achieved through file exchange.  

### 1. Clone and Build

a) For the **ADAS**, follow the instructions “[How to build GEOS ADAS](https://github.com/GEOS-ESM/GEOSadas#how-to-build-geos-adas)”.  As of January 2024, use GEOSadas tag "ADAS4LADAS_GEOSadas-5.30.3".   [TO BE CREATED!!!]
      
b) For the **LDAS**, follow the instructions “[How to build GEOS LDAS](https://github.com/GEOS-ESM/GEOSldas#how-to-build-geosldas)”.  As of January 2024, use GEOSldas tag "LDAS4ADAS_17.13.2".   [TO BE CREATED!!!]

### 2. Configure

**a) ADAS**

Use the general instructions on “[Setting up GEOS ADAS experiments](https://github.com/GEOS-ESM/GEOSadas/wiki/A.-Setting-up-GEOS-ADAS-experiments)" with the following additional guidance:

(i)  When stepping through the `fvsetup` interactive prompts, choose the following answers to couple the ADAS and the LDAS:

```
Land DAS Analysis (y/n)? 
> y
Enable LDAS feedback to model y/n ?
> y
LDAS HOME = [ full path ] ? 
> [full path of user dir ]/[ ldas_exp_coupled_to_adas_central ] 
LDAS HOME for land ensemble = [ full path ] ? 
> [full path of user dir ]/[ ldas_exp_coupled_to_adas_atmens ] 
```

Note: If the ADAS will be run with a 3DVar atmospheric analysis, leave the path for the land ensemble blank.   [THIS INFO NEEDS TO BE ADDED INTO THE fvsetup PROMPT!!!]


(ii)  After fvsetup has completed, change the resource parameter for adding the LDAS increments into the AGCM during the Corrector segment to `LDAS_INCR:  1` in the following files: 

```
run/AGCM.rc.tmpl 
run/atmens/AGCM.rc.tmpl
fcst/AGCM.rc.tmpl
```

The latter two files are not relevant if the ADAS is run with a 3DVar atmospheric analysis or without forecasts, respectively. 


(iii) Edit the following HISTORY files:

```
run/HISTORY.rc.tmpl 
run/atmens/HISTORY.rc.tmpl 
```

to include output of the following land forcing ("lfo") collections:

```
                 'tavg1_2d_lfo_Nx+-'
                 'inst1_2d_lfo_Nx+-' 
```

with the specifications: 

```
                  *_2d_lfo_Nx+-.ref_date:    >>>IOBBKGD<<< , 
                  *_2d_lfo_Nx+-.ref_time:    >>>IOBBKGT<<< ,
                  *_2d_lfo_Nx+-.end_date:    >>>IOEBKGD<<< ,
                  *_2d_lfo_Nx+-.end_time:    >>>IOEBKGT<<< ,
```

[DO WE WANT TO SPECIFY THAT THESE SHOULD BE ON THE CS GRID???]

This triggers the ADAS to generate the surface meteorological forcing data for the LDAS. 

(iv) Edit the following files to include the collections for LDAS forcing (as above):

```
run/silo.arc and 
run/mstorage.arc 
```

**b) LDAS**

Use the general instructions on “[How to Set Up (Configure) and Run GEOSldas](https://github.com/GEOS-ESM/GEOSldas#how-to-set-up-configure-and-run-geosldas)” with the following additional guidance:

(i) When the ADAS is using a Hybrid-4DEnVar atmospheric analysis, two LDAS experiments need to be configured, one that is coupled to the deterministic ("central") component and one that is coupled to the ensemble component of the Hybrid-4DEnVar ADAS.  The resolution (tile space) of each LDAS instance must match that of the corresponding ADAS instance. 

(ii) When creating the `"exe"_input_files` for `ldas_setup`, the following examples provide guidance:

```
GEOSldas/src/Applications/LDAS_App/sample_config_files/LADAS/expinp.txt.Hy4dEnVar.central 
GEOSldas/src/Applications/LDAS_App/sample_config_files/LADAS/expinp.txt.Hy4dEnVar.atmens 
```

(iv) Edit `run/HISTORY.rc` to include output of the Catchment model analysis increments ("catch_progn_incr") collection:

```
For the LDAS coupled to the deterministic ADAS component:     ‘catch_progn_incr’  

For the LDAS coupled to the ADAS ensemble component:          ‘catch_progn_incr0001’.
                                                              ..., 
                                                              ‘catch_progn_incr0032’
```

The following example files can be used as guidance:

```
GEOSldas/src/Applications/LDAS_App/sample_config_files/LADAS/HISTORY.rc.central 
GEOSldas/src/Applications/LDAS_App/sample_config_files/LADAS/HISTORY.rc.atmens 
```

The example file `HISTORY.rc.atmens` was created with the following python script:

```
GEOSldas/src/Applications/LDAS_App/util/config/generate_catchincr_hist.py  
```


### 3. Additional Setup Tasks

**a) Stage initial surface meteorological forcing files**
 
Surface meteorological forcing files for the _**initial**_ LADAS cycle must be provided.  For example, if the initial LADAS cycle is for 20181217 0900z-1500z, the following surface meteorological forcing files are required:
                
```
[ADAS_EXPID]_tavg1_2d_lfo_Nx+- : 20181217 0830z, 0930z, ..., 1430z 
[ADAS_EXPID]_inst1_2d_lfo_Nx+- : 20181217 0900z, 1000z, ..., 1500z  
```
        
These files should match the specifications of the "lfo" output in the ADAS HISTORY.rc files (see above) and must be copied to into the following directories:

```
For the LDAS coupled to the deterministic ADAS component:     [LDASHOME_central]/input/met_forcing/  
For the LDAS coupled to the ADAS ensemble component:          [ADASHOME]/atmens/ensdiag/mem[XXXX]/
```

Note that the asymmetry in the treatment of the surface meteorological forcing files for the deterministic (central) and ensemble components is a consequence of the different treatment of this output in the two components of the ADAS. 

 
### b) Consistency checks:

(i) Ensure that the start date/time matches in the ADAS `recycle/rst` time tag and in the LDAS `run/cap_restart` file. 

(ii) ADAS home directory is stated (as ADAS setup results) in LDAS run script 

(iii) LDAS home directories are stated (as LDAS setup results) in ADAS run script
 
(iv) Model resolutions match in the deterministic component of the ADAS and the corresponding LDAS instance.  Likewise for the ensemble component of the ADAS and the corresponding LDAS instance.  

(v) Number of ensemble members match in the ensemble component of the ADAS and the corresponding LDAS instance.  



### 4. Run LADAS 

Execute `sbatch $FVHOME/run/g5das.j` to start the LADAS run.

### 5. Handling Crashes and Resuming Cycles
  
If a crash occurs in the ADAS, follow the instructions on “Handling Crashes“ and consult the “FAQ“ in [Todling and El Akkraoui (2019)](https://gmao.gsfc.nasa.gov/pubs/docs/Todling1019.pdf).
 
If a crash (or clean exit) occurs in the LDAS, follow the instructions on “[What to Do When GEOSldas Does not Run](https://github.com/GEOS-ESM/GEOSldas/wiki/What-To-Do-When-GEOSldas-Does-Not-Run)”. 
    
Before resuming a cycle, make sure that the ADAS and LDAS start date/time values match. The script 
`GEOSldas/src/Applications/LDAS_App/util/config/rewind_ldas.csh`
can be used to rewind LDAS to the restart date/time of the ADAS. 
