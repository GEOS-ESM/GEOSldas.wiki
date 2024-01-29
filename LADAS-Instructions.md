The LADAS is configured as an atmospheric land coupled data assimilation based on GEOS ADAS and GEOS LDAS.   Two DA systems are built and setup separately. The overall workflow for a LADAS experiment is managed by GEOS ADAS scripts. The coupling between two systems is achieved via script communication and file exchange.  
As of the date (Jan. 2024) the LADAS is built with GEOS ADAS  [GEOSadas-5.30.2](https://github.com/GEOS-ESM/GEOSadas/releases/tag/GEOSadas-5.30.2)  and GEOS LDAS  [v17.13.1](https://github.com/GEOS-ESM/GEOSldas/releases/tag/v17.13.1)


1.	 Building GEOS ADAS 
Please follow the instructions “[How to build GEOS ADAS](https://github.com/GEOS-ESM/GEOSadas#how-to-build-geos-adas)”
      
2.	Building GEOS LDAS 
       Please follow the instructions “[How to build GEOS LDAS](https://github.com/GEOS-ESM/GEOSldas#how-to-build-geosldas)”
       
3.	Setting up GEOS ADAS for LADAS experiment: 

     Please follow the instructions “[Setting up full GEOS ADAS experiments](https://github.com/GEOS-ESM/GEOSadas/wiki/A.-Setting-up-GEOS-ADAS-experiments)" 

          (a)  Please follow the fvsetup in-line prompts regarding the options to couple with GEOS LDAS

          (b)  After setup, verify that coupling is turned on in all AGCM.rc.tmpl: LDAS_INCR:  1                 

          (c)  Edit run/HISTORY.rc.tmpl and run/atmens/HSITORY.rc.tmpl to include the collections for LDAS forcing:

                 'tavg1_2d_lfo_Nx+-'
                 'inst1_2d_lfo_Nx+-' 

          (d)  Edit run/silo.arc and run/mstorage.arc to include the collections for LDAS forcing (as above)

          (e)  Stage LDAS forcing files for the very first cycle forcing files (for example rst time = 20181217 2100z) 
                 
                 $adasexp_tavg1_2d_lfo   20181217 2030z, 2130z, … ,20191218 0230z 
                 $adasexp_inst1_2d_lfo   20181217 2100z, 2200z, …, 20191218 0300z 
  
                     mkdir $FVHOME/recycle/holdforc 

                     copy the initial cycle forcing files to holdforc/ 

                     copy the initial cycle ensemble forcing files to FVHOME/atmens/ensdiag/mem*/  
                     

4.	Setting up GEOS LDAS for LADAS experiment: 
     
      Please follow the instructions “[How to Set Up ( Configure) and Run GEOSldas](https://github.com/GEOS-ESM/GEOSldas#how-to-set-up-configure-and-run-geosldas)”

          (a) Two LDAS experiments need to be setup for coupling to Hy4dEnVar ADAS 

          (b) to edit YOUR_expinp.txt, use the following examples as guidance:

             GEOSldas/src/Applications/LDAS_App/sample_configure_files/LADAS/expinp.txt.Hy4dEnVar.central and expinp.txt.Hy4dEnVar.atmens 

          (c) After the ldas experiment directories are setup, edit run/HISTORY.rc to include land analysis increment collection
 
            for ldas coupled to adas central:     ‘catch_progn_incr’  

            for ldas coupled to adas atmens:      ‘catch_progn_incr0001’.
                                                   ..., 
                                                  ‘catch_progn_incr0032’
                                                                                         
            See a set of examples HISTORY.rc in  GEOSldas/src/Applications/LDAS_App/sample_configure_files/LADAS/

5.	Checking consistencies in the experiment directories: 

    
          (a) Starting date/time are same in ADAS recycle/rst time tag and LDAS/run/cap_restart 

          (b) ADAS home directory is stated (as ADAS setup results) in LDAS run script 

          (c) LDAS home directories are stated (as LDAS setup results) in ADAS run script
 
          (d) Model resolutions are same in ADAS central vs. LDAS central, and ADAS atmens vs. LDAS atmens 


6.	Running LADAS: 

    Submit g5das.j in $FVHOME/ run/ to start the coupled das cycling 

7.	Handling crashes and resuming cycles
  
    If crash occurs in ADAS components, please following the instructions “Handling Crashes“ and “FAQ“ in [Todling and El Akkraoui (2019)](https://gmao.gsfc.nasa.gov/pubs/docs/Todling1019.pdf) 
 
    If crash occurs in LDAS components, please following the instructions “[What to Do When GEOSldas Does not Run](https://github.com/GEOS-ESM/GEOSldas/wiki/What-To-Do-When-GEOSldas-Does-Not-Run)” 
    
    Before resuming a cycle, check and make sure that ADAS and LDAS cycle date/time are in sync. A script "rewind_ldas.csh"  in LDAS repository can be used to rewind LDAS to the restart date/time in sync with that of ADAS. 