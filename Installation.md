
# Installation using `conda` #

The easiest way to install OOrb on Linux and OSX 64-bit systems is using the
conda installer, which requires some form of this package manager to be
installed on your system (e.g., conda, anaconda, miniconda):

```bash
conda install -c defaults -c conda-forge openorb
```

For more details on the OOrb conda package please refer to [this
website](https://github.com/conda-forge/openorb-feedstock).

If you are interested in the `pyoorb` library only, it may be alternatively be installed from PyPI through

```
pip install pyoorb
```
Please note that the PyPI package currently does not include the necessary datafiles for running pyoorb and they must be installed separately as described below.

## Installing additional ephemerides files ##

OpenOrb comes with JPL's DE430 by default. Additional ephemerides 
can be installed using:

```bash
conda install -c defaults -c conda-forge openorb-data-de405
```

for JPL's DE405 or

```bash
conda install -c defaults -c conda-forge openorb-data-bc430
```

for Baer & Chesley (2017).

# Building from source 
## Prerequisites ##

To build OOrb:

  * GNU `make`
  * a Fortran 90/95 compiler (`gfortran` is best tested)
  * `curl` (usually comes with macOS and Linux by default)
  * The `lapack` library (comes with macOS by default)

To run unit tests:

  * `pytest`

To build the documentation:
  * `latex`
  * `dvips`

Optionally, you may also wish to install gnuplot which OOrb uses for plotting and latex for compiling some additional documentation.

An easy way to bootstrap a complete build environment is with
[`conda`](https://conda.io/en/latest/), which comes preinstalled with
the [Anaconda Python Distribution](https://www.anaconda.com/distribution/),
or [Miniconda](https://conda.io/en/latest/miniconda.html). For example,
this will install everything that's needed (including the compilers) on a
macOS machine:

```bash
conda create -n oorb-dev python numpy pytest gfortran_osx-64
conda activate oorb-dev
```

On Linux it's probably better to use your distribution's `gfortran`; simply
omit it from the line above. Of course, distribution packages may also be used for the other dependencies.

## Compilation

### OOrb Command Line Tools

In the root directory of your OOrb installation (=`OORBROOT`) run

```bash
./configure COMPILER TYPE --prefix INSTALL_PATH
```

where `COMPILER` is `gfortran`, `flang`, `conda`, `g95`, `intel`, `absoft`, `compaq`, `ibm`,
`lahey`, or `sun`, and `TYPE` is either `opt` for optimized code or `deb`
for code including debugging information. The `--prefix` line is optional;
if given it tells `make install` where to install the binaries and data
files after they have been built. `conda` is a special option intended for use with libraries installed through `conda` only.

A commonly used configuration is:
```bash
./configure gfortran opt --prefix=/opt/oorb
```
If left unspecified, the install prefix defaults to `/usr/local`.

Once you have configured the source code, run `make` to build it:

```bash
make -j4
```

The `-j4` command line arguments tells `make` to compile up to four targets in
parallel (making a better use of today's multi-core machines). You may wish to replace 4 with the number of threads available on your system.

Now you have a working executable called `oorb` in the `OORBROOT/bin/`
directory. In addition, you need to provide the software
additional data files which will be prepared in the next section.


### Building `pyoorb` -- the OOrb Python Bindings

To build the Python bindings, you must configure OOrb with:

```bash
./configure COMPILER TYPE --with-pyoorb
```

They're not built by default, otherwise. Once configured, running `make` as
discussed in the previous section will both build `oorb` and `pyoorb`.


### Other `configure` options

A few other options are available with `configure`, mostly allowing you to
override default paths and/or executable names:

  * `--with-python=<python interpreter name/path>`
  * `--with-f2py=<f2py compuler name/path>`
  * `--with-pytest=<pytest executable name/path>`

Other compiler options not included in the default builds may be included with the `--with-compiler-options` argument, for example `./configure gfortran --with-compiler-options=-march=native`.

### Building with test coverage logging (for developers)

Running configure with:
```bash
./configure --coverage
```
will link OpenOrb with [`gcov`
coverage](https://gcc.gnu.org/onlinedocs/gcc/Gcov.html) libraries. These
allow the developers to monitor the extent to which the code is covered by
the test suite.

See additional information in the comments next to the `coverage` target in
the [Makefile](Makefile).

# Installing and Setting Up
## Generating and updating additional data files ##

### Planetary ephemerides ###

The [DE430](http://ssd.jpl.nasa.gov/?planet_eph_export) planetary ephemerides provided by the [Solar System Dynamics Group](http://ssd.jpl.nasa.gov/) at the Jet Propulsion Laboratory need to be converted to binary format (e.g., `de430.dat`) only once by doing

```bash
make ephem
```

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
> `./oorb --task=mpcorb --mpcorb=MPCORB.DAT > MPCORB.orb `  



### ET minus UT ###

Updated via the OOrb git repository.

### TAI minus UTC ###

Updated via the OOrb git repository.

### Installing

To install the binaries and data files to their destination directory, run:

```bash
make install
```

This will copy all that's needed into the directory given by `--prefix` to
`./configure` (or `/usr/local`, if none was given). As most Unix
distributions have `/usr/local/bin` on the default path, you should now be able
to run oorb by typing `oorb`.

If configured to build `pyoorb`, `pyoorb` will be installed into the default
`site-path` path of the Python used to build it. This means you'll be able
to `import pyoorb` from Python without any special setup. If you wish to
install `pyoorb` elsewhere, you can customize its install path with:

```bash
env PYTHON_SITE_PATH=/where/pyoorb/should/be/installed make install 
```

Note that you will have to add that path to `PYTHONPATH`, to make `pyoorb`
discoverable to Python.

### Running from the source directory ##

If you wish to run `oorb` from the source directory, you need to tell it
where to find the different files.  This is easiest to do through
environment variables which you declare in the configuration file for the
shell (e.g., `.profile` on Mac OS X and `.bash_profile` on Linux).  For the
Bash shell you need to add something like the following lines to the configuration file of
your shell:

```bash
export OORBROOT=$HOME/oorb
export OORB_DATA=$OORBROOT/data
export OORB_CONF=$OORBROOT/main/oorb.conf
export OORB_GNUPLOT_SCRIPTS_DIR=$OORBROOT/gnuplot/
```

Of course, if you have stored the files elsewhere, adapt the above to your setup.
If the above variables are not defined, oorb will look for the data files in `PREFIX/share/oorb`
and `PREFIX/share/oorb/gnuplot` for the gnuplot scripts, where `PREFIX` is an argument given during compilation.
A packaged version of oorb may install the relevant files into the correct locations automatically.




