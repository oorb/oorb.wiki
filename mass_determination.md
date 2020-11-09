OpenOrb currently has two separate tasks for asteroid mass estimation. For both tasks, we recommend that orbits (ORBITFILE) are computed via oorb's `lsl` task first.

## --task=mass_estimation_march --obs-in=OBSERVATIONFILE --orb-in=ORBITFILE --output=OUTFILE ##

This is the marching algorithm detailed in [Siltala & Granvik (2017)](https://arxiv.org/abs/1706.09208). Here `OBSERVATIONFILE` contains the input astrometry and `ORBITFILE` contains input orbits for each asteroid with the single perturbing asteroid as the first one. OUTFILE will contain the task's output where the first column of each row corresponds to the tested mass followed by chi-square values for both the perturbing and the test asteroid. Additionally, residuals corresponding to the best-fit mass are outputted to OUTFILE.res.

Optionally a `--resolution` parameter may be given to specify the number of masses that are tested by the algorithm. As a general rule, higher values lead to more precise results at the expense of computation time. If not explicitly given, the default is `--resolution=300`.

## --task=mass_estimation_mcmc --obs-in=OBSERVATIONFILE --orb-in=ORBITFILE --output=OUTFILE --adaptation=gaswam --nperturber=1 --norb=50000 ##

This is the mass estimation algorithm as detailed in Siltala & Granvik [(2017](https://arxiv.org/abs/1706.09208),[2020)](https://arxiv.org/pdf/1911.05418.pdf)

`--adaptation` specifies the MCMC flavor used which can be either `none`, `AM`, `ASWAM`, `RAM` or `GASWAM` where the GASWAM is the default.
Respectively, these correspond to no adaptation whatsoever, the AM algorithm from our 2017 paper and the ASWAM, RAM and GASWAM algorithms described in the 2020 paper. GASWAM is recommended. 

`--nperturber` specifies the number of perturbing asteroids whose mass is to be determined with 1 as the default value. 

`--norb` specified the desired number of accepted MCMC proposals. 50000 is the default.

Optionally, should one wish to resume a previous MCMC run, this can be done by specifying `--mcmc-in=MCMCFILE` and `--cov-in=COVFILE` where MCMCFILE is a previous result file whereas COVFILE is the corresponding .cov file.

The MCMC output is organized into several different files: `OUTFILE.cov` contains the latest MCMC proposal matrix (updated every 500 accepted proposals), `OUTFILE.res` the residuals of every fifth accepted proposal, `OUTFILE.mean.res` the mean residuals over all accepted proposals (updated every 500th accepted proposal)

The residuals are outputted per object and separated by lines of four asterisks (* * * *) while whole sets from separate proposals are separated by the line 'END'. Per line, the RA & Dec residuals are shown in arc seconds followed by an integer denoting whether the observation has been rejected as an outlier (1 = not an outlier, 0 = is an outlier).

Finally, `OUTFILE` contains a line for each accepted proposal in the chain. Per line, it contains:
The number of accepted proposals so far, the total number of attempted proposals so far, the number of perturbing asteroids included, the total number of asteroids, the epoch the Cartesian state vectors correspond to, followed by the designations, Cartesian state vectors (in AU and AU/d), chi-square values, and masses (-1 for test asteroids) of each individual asteroid, and finally, the total chi2 value followed by  the probability density value and the reduced chi2 value and, finally, the number of times an individual proposal was accepted.
