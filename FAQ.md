# FAQ #

## Usage ##


### How do I include asteroidal perturbations in my computation? ###

The new asteroidal perturbations feature may be enabled by toggling
perturber.asteroids in the configuration file. Note that downloading
the BC430 asteroid ephemerides is necessary for this purpose (see data
files section). The file `asteroid_indices.txt` contains the
designations of each massive asteroid included in BC430 in descending
order in terms of mass. To exclude perturbations of individual
asteroid(s), comment out their corresponding lines with a hash (\#).

Note that this is a very new feature and bugs may exist. Should
problems arise, please raise an issue on Github.


### Can I input multiple observation files simultaneously? ###

Yes. Simply add each observation file into --obs-in separated by
commas and OpenOrb will seamlessly include observations from each file
into the computation.

> `oorb --obs-in=OBSERVATIONFILE1,OBSERVATIONFILE2,OBSERVATIONFILE3`


### Can I specify a date for which I want an ephemeris to be computed? ###

No. At the moment the only option is to first explicitly propagate the orbits to the desired date by using, e.g.,

> `oorb --task=propagation --epoch-mjd-utc=DATE --orb-in=ORBITFILEIN --orb-out=ORBITFILEOUT`

and then compute the ephemeris using, e.g.,

> `oorb --task=ephemeris --orb-in=ORBBITFILEOUT`

Note that there is no algorithmic reason why you couldn't specify an option like `--epoch-mjd-utc=DATE` to `--task=ephemeris`. The option just doesn't exist (yet!).

### I've been seeing the following warning message quite frequently: "Could not find inverse of inverse covariance matrix." Should I be concerned, or is this normal? ###

This is normal and has to do with the numerical instability of the matrix
inversion. The information matrix, for which the inversion fails, typically has a large condition number, that is, the inversion results are not accurate, and in this particular case a solution cannot even be found. For a sampling method the impact of the failure on the overall results is expected to be negligible because a successful solution can probably be obtained in the immediate vicinity of the failed one.


### Is there an OOrb Users mailing list? ###

Yes there is. Go to http://groups.google.com/group/oorb.


## Miscellaneous ##

### Why are the Python wrappers not working anymore? ###

The Python wrappers are under heavy development and change fairly frequently. Use the command-line executable if you need a more stable platform.

# Licensing information #

OpenOrb is free software: you can redistribute it and/or modify it
under the terms of the GNU General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

OpenOrb is distributed in the hope that it will be useful, but
WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the GNU
General Public License for more details.

You should receive a copy of the GNU General Public License along 
with OpenOrb. If not, see <http://www.gnu.org/licenses/>.