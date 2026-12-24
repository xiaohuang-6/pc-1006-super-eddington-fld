# PC-1006 — Partial Computational Result

Machine-verified partial result for Physics Commons **`PC-1006`** (*Mass retention and radiative efficiency in super-Eddington black-hole accretion*):

- **1,536-run 2D axisymmetric FLD super-Eddington disk sweep (`256×96`, `1536/1536` converged): `f_ret in [0.5885, 0.9749]`, `eta_rad in [0.1063, 2.5779]`**
- See [`proof.md`](proof.md) for the full observable table and honest scope limits.
- Reproduce with `PYTHONDONTWRITEBYTECODE=1 bash verify.sh` (`check_output.txt` SHA-256 `590910585807a68e2fe88760e910fc2c9d571641c47ff36a374de07fe2124922`, byte-identical twice, `4/4` tamper tests rejected).
