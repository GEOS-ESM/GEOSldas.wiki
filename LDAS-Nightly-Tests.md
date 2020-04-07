### Introduction

The LDAS Nightly Tests are a set of short, self-contained `GEOSldas` runs that mimic important applications (e..g., the SMAP L4_SM).  

**Objective**:  If at all possible, the modified and original source code should generate test run output that is binary identical. If so, the modifications are considered "zero-diff" ([see Pull Requests](https://github.com/GEOS-ESM/GEOSldas/wiki/Protocol-for-GEOSldas-Pull-requests)).

**Any changes in the** `GEOSldas` **or** `GEOSgcm_GridComp` **repositories must be tested** because `GEOSldas` includes the `GEOSgcm_GridComp` repository via `GEOSldas/Externals.cfg`.

The reference runs for the tests use the respective `develop` branches.

The LDAS tests also check for differences in model diagnostic output (incl. netcdf, binary, and text files), in addition to differences in restart/checkpoint files.  

Suppose you have updates on one or both of two branches: 
1. `b_mygeosldas`    for `GEOSldas` 
2. `b_mygcmgridcomp` for `GEOSgcm_GridComp`


### Step 1: Push branch[es] to GitHub

Make sure `b_mygeosldas` and/or `b_mygcmgridcomp` have been pushed to GitHub.

If your modifications _only_ impact `GEOSldas`, make sure `GEOSldas/Externals.cfg` is pointed to the develop branch of `GEOSgcm_GridComp`.

If your modifications _only_ impact `GEOSgcm_GridComp`:
1. Create a new `GEOSldas` branch `b_mygeosldas` off the `develop` branch.
2. Edit `GEOSldas/Externals.cfg` and point `GEOSgcm_GridComp` to your branch `b_mygcmgridcomp` as follows:
```script
[GEOSgcm_GridComp]
...
branch = b_mygcmgridcomp
```
3. Commit and push to GitHub.


### Step 2: Run Test Script

Make sure `nccmp` is in your PATH.  It is available here:
| System           | Path                                               |
|------------------|----------------------------------------------------|
| NCCS SLES11      | `/discover/home/mathomp4/local-SLES11/bin/nccmp`   |
| NCCS SLES12      | `/usr/local/other/nccmp/1.8.2.1/gcc-9.2/bin/nccmp` |

Then run the following commands:
```script
cd /discover/home/mathomp4/SI_Team/scripts/systest/

./LDAS_Nightly_Cron.csh -b [branch] -e [email] -s [sponsor] -t conus -t global -t globalcs -t globalcscn  
```
where `[branch]` is your `GEOSldas` branch name (e.g., `b_mygeosldas`), 
`[email]` is your email address, and 
`[sponsor]` is your NCCS sponsor code (e.g., `g0610`).
The `-t` arguments specify the specific set of tests that must be conducted by developers (see below for details).

(The `LDAS_Nightly_Cron.csh` script can be executed with a subset of these tests, but `-t conus` **must always** be selected as the **first** test because the script re-uses the checkout and build generated during the "conus" test.)

### Test results

Upon completion, the script will send an email with a summary of the test results.  A typical test summary is shown here: 

```script
Full Log File: /discover/nobackup/[username]/GEOSldas_nightly/logs/LDAS/[YYYY-MM-DD]/log.[HH:MM:SS]

Runtype    CVS  Build Build Time Model Run/Compare Assim Run/Compare
--------------------------------------------------------------------
conus       --  pass  11 min     pass/pass          -- / -- 
global      --  pass   --        pass/pass         pass/pass
globalcs    --  pass   --        pass/pass          -- / -- 
globalcscn  --  pass   --        pass/pass          -- / -- 
```

See the "Full Log File" for additional information.

If 'fail' appears anywhere, the modifications are _not_ zero-diff. Nonzero-diff results, even when unavoidable or intentional, require special approval from the modeling and land assimilation leads before they can be merged ([see Pull Requests](https://github.com/GEOS-ESM/GEOSldas/wiki/Protocol-for-GEOSldas-Pull-requests)). 

Occasionally, tests may fail because of issues with Discover or because the team is in the process of updating the test baseline. If you think this may happening, please check with the gatekeepers or the software infrastructure team. 


### Suite of LDAS tests

The tests cover different aspects of the LDAS:
* "conus" is a Catchment model simulation over the CONUS domain in the EASEv2 tile space.
* "global" is a global Catchment model simulation in the EASEv2 tile space, with the "assimilation" case testing GEOSldas as used SMAP L4_SM system.
* "globalcs" is a global Catchment model simulation in the cube-sphere tile space.
* "globalcscn" is a global CatchmentCN model simulation in the cube-sphere tile space.

Additional LDAS tests with debug and/or GNU-compiler builds are available (see `/discover/nobackup/mathomp4/SystemTests/runs/`).

 
