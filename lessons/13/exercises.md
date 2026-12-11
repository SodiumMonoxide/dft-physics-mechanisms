# Can one exchange constant explain a family of spin states? — exercises and worked solutions

## Exercises

### 1. Count bonds

There are three bonds per cell whose relative alignment changes from parallel to antiparallel; all other bonds are unchanged. The parallel state lies 30 meV per cell higher. For H = J Σ⟨ij⟩ sᵢ·sⱼ with classical unit spins and each bond counted once, what is J?

### 2. Predict before extending

The nearest-neighbor dot-product sums for A, B and C are +4, −4 and 0. Their DFT energies relative to B are 32, 0 and 22 meV per cell. Fit A and B, predict C and quantify the residual.

### 3. Make two couplings identifiable

You suspect first- and second-neighbor exchanges. Every selected pattern happens to have second-neighbor sum equal to twice its first-neighbor sum. Is fitting more such patterns helpful? Design a better set.

## Worked solutions

### 1. Exchange scale

For the stated convention each flipped bond contributes 2J to the parallel-minus-antiparallel difference. Thus 6J = 30 meV and J = +5 meV. A Hamiltonian with an explicit leading minus sign would label this coupling differently.

### 2. Held-out energy

Use E = C₀ + J times the correlation sum. The slope is 32/8 = 4 meV. At zero correlation the predicted energy is 16 meV above B. The observed energy exceeds it by 6 meV per cell. If this exceeds the uncertainty, examine longer-range couplings and longitudinal moment changes; the residual alone cannot select one.

### 3. Rank of the comparison

Such patterns constrain only J₁ + 2J₂. Construct patterns with equal first-neighbor sums and distinct second-neighbor sums, plus another pattern with a different first-neighbor sum. Verify independent correlation differences, consistent bond counting, and a held-out energy before interpreting individual exchanges.
