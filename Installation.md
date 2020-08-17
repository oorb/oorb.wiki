# Installation #

## Requirements ##

  * git
  * make
  * a Fortran 90/95 compiler

Optionally, you may also wish to install gnuplot which OOrb uses for plotting and latex for compiling some additional documentation.

## Compiling ##

In the root directory of your OOrb installation (=`OORBROOT`) do

> `make all_clean`

> `./configure COMPILER TYPE`

where `COMPILER` is `gfortran`, `g95`, `intel`, `absoft`, `compaq`, `ibm`, `lahey`, or `sun`, and `TYPE` is either `opt` for optimized code or `deb` for code including debugging information. Then do

> `cd main/`

> `make oorb`

Now you have a working executable called `oorb` in the `OORBROOT/main/` directory. To do something useful, you need to provide the software additional data files which will be prepared in the next section.


## Generating and updating additional data files ##

### Planetary ephemerides ###

The [DE405](http://ssd.jpl.nasa.gov/?planet_eph_export) planetary ephemerides provided by the [Solar System Dynamics Group](http://ssd.jpl.nasa.gov/) at the Jet Propulsion Laboratory need to be converted to binary format (e.g., `de430.dat`) only once by doing

> `cd OORBROOT/data/JPL_ephemeris/`

> `make`

> `make test`

### BC430 Asteroid ephemerides ### 

Usage of the BC430 asteroid ephemerides [(Baer & Chesley, 2017)](http://iopscience.iop.org/article/10.3847/1538-3881/aa7de8/pdf)
requires the files `asteroid_ephemeris.txt`, `asteroid_masses.txt`,
and `asteroid_indices.txt`. These can be obtained as follows:

> cd `OORBROOT/data/`

> `./getBC430`

or alternatively directly through Baer's Google drive at
https://docs.google.com/document/d/1bZIpK99YNwYnxNLsaMsxfrY6fJ-wGRNWNcDzWmGvP9s/edit

### IAU/MPC Observatory codes and positions ###

The [Minor Planet Center](http://www.cfa.harvard.edu/iau/mpc.html) updates the [observatory codes](http://www.cfa.harvard.edu/iau/lists/ObsCodes.html) on a daily basis, but an update is not necessarily required until you stumble upon observations from an observatory which isn't listed in your version of the file.

> `cd OORBROOT/data/`

> `./updateOBSCODE`

updates a file called `OBSCODE.dat`.

### MPCORB orbit database ### 

You may find the MPCORB orbit database useful for e.g. initial orbits to use with OOrb's least-squares solver. This may be obtained in the following manner:

> `wget https://www.minorplanetcenter.net/iau/MPCORB/MPCORB.DAT`  
> `./oorb --task=mpcorb --mpcorb=MPCORB.dat > MPCORB.orb `  



### ET minus UT ###

Updated via the OOrb git repository.

### TAI minus UTC ###

Updated via the OOrb git repository.

## Setting environment variables ##

Finally, you need to tell `oorb` where to find the different files. This is easiest to do through environment variables which you declare in the configuration file for the shell (e.g., `.profile` on Mac OS X and `.bash_profile` on Linux). For the Bash shell you need to add the following lines to the configuration file of your shell:

> `export OORB_DATA=OORBROOT/data`

> `export OORB_CONF=OORBROOT/main/oorb.conf`

> `export OORB_GNUPLOT_SCRIPTS_DIR=OORBROOT/gnuplot/`