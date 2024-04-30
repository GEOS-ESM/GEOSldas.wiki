The best number of nodes and tasks (or processors) for a simulation depends on many aspects, including:
- Number of ensemble members
- Number of tiles in domain
  - Domain size
  - Resolution
- Tile space (cube-sphere vs. EASE) 
- I/O configuration (HISTORY, restarts)
- Hardware details (node type)
 
**Requesting more nodes or tasks does not necessarily speed up a simulation and may just waste resources.**  

The following processor layouts for global domains can serve as a rough guide for NCCS/Discover:

```
---------------------------------------------------------------------------------
|  N_ens  |  Resolution  |  # Tiles  |  Node Type  |  # Nodes  |  # Tasks/Node  |
---------------------------------------------------------------------------------
|    1    |  EASEv2_M36  |    ~100k  |     cas     |    1-2    |       46       |
|    1    |  EASEv2_M09  |  ~1,600k  |     cas     |    1-3    |       46       |
|    1    |  EASEv2_M09  |  ~1,600k  |     mil     |    1-2    |      126       |
|    1    |  CF90        |  ~475k    |     cas     |    2      |       46       |
---------------------------------------------------------------------------------
|   24    |  EASEv2_M09  |  ~1,600k  |     cas     |    1-3    |       46       |
|   24    |  EASEv2_M09  |  ~1,600k  |     mil     |    1-2    |      126       |
---------------------------------------------------------------------------------
```

Typically, data assimilation does not substantially alter the cost of a simulation or its scaling behavior beyond the need for an ensemble simulation. 

These suggestions are based on wall-time requirements for several simulations that are configured like the LDAS_GLOBAL/model and LDAS_GLOBAL/assim [test cases](https://github.com/GEOS-ESM/GEOSldas/wiki/LDAS-Nightly-Tests), except for the processor layout and the length of the simulation.  The graphics below plot wall time vs number of tasks (excluding time for initialization, finalization, and post-processing).

![image](https://github.com/GEOS-ESM/GEOSldas/assets/52509753/a33cbc7a-6711-4e5e-bac5-3cc0d42cf6bf)

![image](https://github.com/GEOS-ESM/GEOSldas/assets/52509753/2ad21159-07b2-45d0-97c0-55cf459cf382)

![image](https://github.com/GEOS-ESM/GEOSldas/assets/52509753/68aa7e4f-0506-4278-9b62-52fecd0fa7bb)