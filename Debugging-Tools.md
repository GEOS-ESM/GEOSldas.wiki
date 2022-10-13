### Steps to debug GEOSldas using applications such as Totalview or DDT :

1) Compile GEOSldas for debugging:  `parallel_build.csh -debug`.  This will build GEOSldas in `./build-Debug/` and install into `./install-Debug/`. 

2) Follow the [README.md](https://github.com/GEOS-ESM/GEOSldas/blob/main/README.md) instructions to set up and run the experiment _**except**_ for the final step (i.e., do **_not_** run `sbatch lenkf.j`).  Instead, execute `./lenkf.j -debug`, which would load and launch totalview 

3) After totalview is launched, it prompts a window asking "what would you like to debug?". Choose "a new parallel program". Then you would be asked to select parallel system setting. Choose "intel MPI-Hydra" and Fill in the number of processors you want. The next window would ask to pick the executable, which is GEOSldas.x in the install-Debug/bin directory ( or the linked build/bin directory)  


### NCCS Users:

Use the ["module" command](https://www.nccs.nasa.gov/nccs-users/instructional/using-discover/miscellaneous/using-modules) to "load" a recent version of the [available debugging tools](https://www.nccs.nasa.gov/nccs-users/instructional/using-discover/monitoring-optimization/debugging-tools).

To use debugging tools **at NCCS, you need to be on an interactive compute node**, which can be obtained with the following command:
```
xalloc --ntasks=28 --time=01:00:00 --account=[NCCS_COMPUTATIONAL_PROJECT_NUMBER]
```

Configure the debugging run following the [instructions](https://www.nccs.nasa.gov/nccs-users/instructional/using-discover/monitoring-optimization/debugging-tools) for MPI.  (See item 4 above.)

Note: Debuggers may run out of licenses if too many processors are used; 28 processors are recommended.