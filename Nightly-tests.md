### This page explains how to run the GEOSldas Nightly Tests.  

If a source code change passes this set of tests, it is considered zero-diff ([see Pull Requests](https://github.com/GEOS-ESM/GEOSldas/wiki/Pull-requests)).  Note that the `GEOSldas` tests also check for differences in model diagnostic variables, in addition to differences in restart/checkpoint files.  

Because `GEOSldas` includes the `GEOSgcm_GridComp` repository via `GEOSldas/Externals.cfg`, any changes in the `GEOSldas` or `GEOSgcm_GridComp` repositories need to tested.

The reference model/assimilation runs for the tests use the respective `develop` branches.

Suppose your updates are on two branches: 
1. `b_geosldas` for `GEOSldas` 
2. `b_gcmgridcomp` for `GEOSgcm_GridComp`

Skip to STEP 3 if you are using the (protected) `develop` branch of `GEOSgcm_GridComp`.

### STEP 1
Add, commit and push all updates in branch `b_gcmgridcomp`.

### STEP 2
In addition to your updates in `b_geosldas`, edit `GEOSldas/Externals.cfg` and point `GEOSgcm_GridComp` to your branch `b_gcmgridcomp` as follows:

`[GEOSgcm_GridComp]`

`...`

`branch = b_gcmgridcomp`

### STEP 3
Add, commit and push all updates in `GEOSldas` to branch `b_geosldas`, including the modified `GEOSldas/Externals.cfg` file. 

### STEP 4
Build `GEOSldas`.

### STEP 5
Go to the `install/bin` directory and run the following command:

`./GEOSldas_nightlytest -e [your_email_address] -g b_geosldas`

Upon completion, the script will send an email with a summary of the test results.  A typical test summary is shown below. 

If 'fail' appears anywhere, the modifications are not zero-diff.  Intentional nonzero-diff results require the approval from the land modeling and assimilation leads before they can be merged ([see Pull Requests](https://github.com/GEOS-ESM/GEOSldas/wiki/Pull-requests)). 

_**[TBD: ADD BRIEF OVERVIEW OF NIGHTLY TESTS HERE OR ON NEW PAGE]**_

`Full Log File: /discover/nobackup/[yourname]/GEOSldas_nightly/logs/LDAS/[date]/log.[time]`

`Runtype    CVS  Build Build Time Model Run/Compare Assim Run/Compare`

`-------    ---  ----- ---------- ----------------- -----------------`

`conus       --  pass  11 min     pass/pass          -- / -- `        
`global      --  pass   --        pass/pass         pass/pass`       
`globalcs    --  pass   --        pass/pass          -- / -- `        