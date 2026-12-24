# PC-1006: 1,536-run 2D axisymmetric FLD super-Eddington disk sweep (`256×96`, `1536/1536` converged): `f_ret in [0.5885, 0.9749]`, `eta_rad in [0.1063, 2.5779]`

Machine-verified **partial computational result** for Physics Commons problem **`PC-1006`** (*Mass retention and radiative efficiency in super-Eddington black-hole accretion*).

> **Honest scope boundary:** Steady/relaxation 2D FLD radiation-hydrodynamics surrogate (not full 3D GR-RMHD with self-consistent magnetic flux transport and neutrino/pair physics).

## 1. Key Physics Summary

- **Headline result:** 1,536-run 2D axisymmetric FLD super-Eddington disk sweep (`256×96`, `1536/1536` converged): `f_ret in [0.5885, 0.9749]`, `eta_rad in [0.1063, 2.5779]`
- **Shards archived:** `16` completed non-smoke shard(s) (`data/results*.json.gz`), zero NaN/Inf values.
- **Source code:** `data/solve.cpp.gz` (lossless `gzip -9 -n`).

## 2. Reproducible Observable Table

| `mdot_sup` (binned) | `n` | Converged | `mean f_ret` | `mean eta_rad` | `mean eta_wind` | `mean beaming_b` |
|---:|---:|---:|---:|---:|---:|---:|
| 1.00 | 48 | 48 | 0.9481 | 0.7326 | 0.00512 | 2.7106 |
| 1.74 | 48 | 48 | 0.9223 | 0.7109 | 0.00742 | 2.7288 |
| 3.02 | 48 | 48 | 0.9032 | 0.6925 | 0.00892 | 2.7399 |
| 5.24 | 48 | 48 | 0.8762 | 0.6695 | 0.01110 | 2.7486 |
| 9.10 | 48 | 48 | 0.8383 | 0.6387 | 0.01422 | 2.7577 |
| 15.80 | 48 | 48 | 0.7930 | 0.6030 | 0.01804 | 2.7698 |
| 27.44 | 48 | 48 | 0.7540 | 0.5731 | 0.02155 | 2.7883 |
| 47.65 | 48 | 48 | 0.7322 | 0.5572 | 0.02370 | 2.8079 |
| 82.75 | 48 | 48 | 0.7208 | 0.5493 | 0.02470 | 2.8119 |
| 143.71 | 48 | 48 | 0.7114 | 0.5416 | 0.02530 | 2.8135 |
| 249.58 | 48 | 48 | 0.7030 | 0.5333 | 0.02569 | 2.8143 |
| 300.00 | 48 | 48 | 0.7005 | 0.5304 | 0.02578 | 2.8145 |

## 3. Verification

Pure Python 3 standard library only (zero external dependencies):

```bash
PYTHONDONTWRITEBYTECODE=1 bash verify.sh
```

- Verified byte-identical across 2 consecutive runs (`check_output.txt` SHA-256 `590910585807a68e2fe88760e910fc2c9d571641c47ff36a374de07fe2124922`).
- Rejects `4/4` fail-closed tamper tests (`bad_manifest_sha`, `perturbed_shard_count`, `perturbed_observable`, `perturbed_flag`).
