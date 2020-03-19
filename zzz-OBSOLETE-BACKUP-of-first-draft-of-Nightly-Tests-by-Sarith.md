## How to Run GEOSldas Nightly Tests

This is a mandatory test before a pull request to GEOSldas or GEOSgcm_GridComp repositories.

Suppose your updates are on two branches: 1) b_geosldas, and 2) b_gcmgridcomp in GEOSldas and GEOSgcm_GridComp repositories, respectively. If you do not have updates in GEOSgcm_GridComp skip to Step 3 without worrying about GEOSldas/Externals.cfg.

### STEP 1
Add, commit and push all updates in b_gcmgridcomp

### STEP 2
In addition to your updates in b_geosldas, edit GEOSldas/Externals.cfg and set GEOSgcm_GridComp branch to b_gcmgridcomp (see below 5th line "branch").

`[GEOSgcm_GridComp]`

`required = True`

`repo_url = git@github.com:GEOS-ESM/GEOSgcm_GridComp.git`

`local_path = ./src/Components/GEOSldas_GridComp/@GEOSgcm_GridComp`

`branch = b_gcmgridcomp`

`protocol = git`

`sparse = ../../../../config/GEOSgcm_GridComp_ldas.sparse`

### STEP 3
Add, commit and push all updates in GEOSldas including the modified GEOSldas/Externals.cfg file to b_geosldas. 
Build GEOSldas.

### STEP 4
Go to install/bin and enter below command:

./GEOSldas_nightlytest -e `your_email` -g `b_geosldas`

Upon completion, the script will email a summary of test results to you. A typical test summary should look like below. If 'fail' appears for any of the 3 tests, your modifications have failed the test. 

`Full Log File: /discover/nobackup/[yourname]/GEOSldas_nightly/logs/LDAS/[date]/log.[time]`

`Runtype    CVS  Build Build Time Model Run/Compare Assim Run/Compare`

`-------    ---  ----- ---------- ----------------- -----------------`

`conus       --  pass  11 min     pass/pass          -- / -- `        
`global      --  pass   --        pass/pass         pass/pass`       
`globalcs    --  pass   --        pass/pass          -- / -- `        