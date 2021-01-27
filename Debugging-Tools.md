### Building GEOSldas for Debugging:

To use debugging applications such as Totalview or DDT, compile GEOSldas with the `debug` flag:
```
parallel_build.csh -debug
```
This will build GEOSldas in `./build-Debug/` and install into `./install-Debug/`. 

### NCCS Users:

For an overview of available debugging tools and how to use them, follow [this link](https://www.nccs.nasa.gov/nccs-users/instructional/using-discover/monitoring-optimization/debugging-tools).

To use debugging tools at NCCS, get an interactive job using the following command:
```
xalloc --ntasks=28 --time=01:00:00 --account=[NCCS_COMPUTATIONAL_PROJECT_NUMBER]
```

_**[NEED TO VERIFY.]**_ Users can launch `lenkf.j 1` for Totalview  or `lenkf.j 2` for DDT  to debug GEOSldas interactively. 

After the Debugger has launched, configure the debugging run following the [instructions](https://www.nccs.nasa.gov/nccs-users/instructional/using-discover/monitoring-optimization/debugging-tools) for MPI (GEOSldas uses OpenMPI).

Note: Debuggers may run out of licenses if too many processors are used; 28 processors are recommended.