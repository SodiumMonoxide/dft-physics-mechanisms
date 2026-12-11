# What survives when the average distortion vanishes? — exercises and worked solutions

## Exercises

### 1. Translate a well depth

A local double well has a depth of 15 meV. Estimate the temperature at which thermal energy is comparable and state why this does not fix the ordering temperature.

### 2. Read a coordinate distribution

At one temperature a symmetric distribution places half the cells near +0.10 Å and half near −0.10 Å, with negligible within-peak spread. Estimate the mean and root mean square Q. Is the local sign random across neighbors?

### 3. Resolve an averaging ambiguity

A short trajectory shows a high-symmetry structure after averaging over the entire supercell and run. Give a test for switching within cells versus cancellation among static domains.

## Worked solutions

### 1. Energy scale

With Boltzmann's constant about 0.086 meV/K, 15 meV is about 174 K. A local barrier constrains hopping and sampling. Collective ordering also depends on couplings, entropy and the effective degrees of freedom. The barrier from a coherent periodic displacement may differ from a local activation barrier.

### 2. Moments and missing information

The mean is approximately zero and the root mean square is approximately 0.10 Å. The single-site histogram provides no neighbor information. Measure pair correlations or spatial maps to distinguish aligned domains from uncorrelated sites.

### 3. Time and space

Save per-cell signed coordinates at a cadence that resolves motion and inspect site-resolved time traces, histograms and sign autocorrelations. Also compute spatial correlations and domain maps. Persistent site signs with long spatial correlation support domain cancellation; repeated flips on individual sites support temporal averaging. Replicate or lengthen a run trapped in one sector.
