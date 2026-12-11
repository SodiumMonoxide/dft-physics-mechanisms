# Exercises and worked solutions

## Questions

### 1. Distinguish pair correlations from net moment

A pair is antiparallel in 70% of the snapshots and parallel in 30%; orientations of the pair as a whole are isotropic. Compute the mean dot product and mean vector moment for unit spins.

### 2. Test a one-shell model

At fixed geometry the curvatures are 3.0, 3.6 and 4.2 for nearest-neighbor correlations −1, 0 and +1. Predict the curvature at correlation −0.5. A held-out configuration gives 3.9 there. What does the discrepancy suggest?

### 3. Design a temperature comparison

A zero-spin calculation gives no softening above the Néel temperature, while experiment shows a broad phonon anomaly. Which configurations and experimental quantities would distinguish short-range magnetism from ordinary volume effects?

## Worked solutions

### 1. Average the appropriate observable

The pair correlation is 0.70×(−1)+0.30×(+1) = **−0.40**. Isotropic averaging gives a zero mean vector moment. The nonzero scalar average is precisely the channel a spin-pair coupling can retain.

### 2. Check the out-of-sample residual

These training values give K = 3.6 + 0.6 C, so the prediction at −0.5 is **3.3**. The residual is +0.6. Check moment amplitudes, further-neighbor correlations and structural equivalence before interpreting the fitted coefficient. A shared nearest-neighbor correlation is insufficient to predict this sample at that accuracy.

### 3. Preserve the local physics

Generate multiple arrangements with finite moments and several short-range correlations at the same geometry. Vary volume separately to estimate its contribution. Compare a modeled spin-ensemble trend with measured lattice parameters, diffuse magnetic scattering and a mode-resolved phonon frequency. Estimate nonmagnetic anharmonic shifts as another alternative.
