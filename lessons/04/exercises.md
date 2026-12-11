# Choosing orbitals for a minimal model — exercises and worked solutions

## Questions

1. An isolated one-orbital chain band widens from 1.6 to 2.0 eV. Estimate the two nearest-neighbor hopping magnitudes and their fractional change.

2. Referenced to a common potential, the band edges move from (−1.0, +1.0) to (−1.3, +1.1) eV in a nearest-neighbor chain model. Estimate changes in onsite energy and hopping magnitude.

3. Two two-orbital models reproduce the same gap. One assigns the gap to onsite splitting; the other assigns it to inter-orbital hopping. Propose a test using DFT outputs beyond the gap size.

## Worked solutions

1. The magnitudes are W/4, or 0.40 and 0.50 eV. The increase relative to the initial value is 25%. This estimate assumes the one-band, nearest-neighbor dispersion.

2. The midpoint moves from 0 to −0.1 eV, the onsite shift. The width grows from 2.0 to 2.4 eV, so hopping magnitude grows from 0.5 to 0.6 eV. Tracking the lower edge alone would mix these two contributions.

3. Use consistent projectors to track orbital character on both branches as a function of wave vector and signed distortion. Test each fitted model at a second distortion and near the expected interchange of character. Hybridization predicts mixing controlled by the off-diagonal element and detuning. An onsite-only shift in a fixed uncoupled basis cannot by itself reproduce an avoided crossing between the two uncoupled levels.
