OpenOrb currently has two separate tasks for asteroid mass estimation.

## --task=mass_estimation_march --obs-in=OBSERVATIONFILE --orb-in=ORBITFILE --output=OUTFILE ##

This is the marching algorithm detailed in [Siltala & Granvik (2017)](https://arxiv.org/abs/1706.09208). Here `OBSERVATIONFILE` (use of suffix, such as **.mpc or**.des, is mandatory!) contains the input astrometry and `ORBITFILE` contains input orbits for each asteroid with the single perturbing asteroid as the first one. OUTFILE will contain the task's output where the first column of each row corresponds to the tested mass followed by chi-square values for both the perturbing and the test asteroid. Additionally, residuals corresponding to the best-fit mass are outputted to OUTFILE.res.

## --task=mass_estimation_mcmc --obs-in=OBSERVATIONFILE --orb-in=ORBITFILE --output=OUTFILE