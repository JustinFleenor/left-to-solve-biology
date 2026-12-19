# Eden / FPP Time Constant on $\mathbb{Z}^2$ — JustinFleenor-2

## Claimed Interval
- **Lower bound**: `400436672048/1000000000000` (`0.400436672048`)
- **Upper bound**: `503/1000` (`0.503`)
- **Gain over PR #1191 / #14475 (`0.400422862040`)**: `+0.000013810008` (`+13,810,008` ticks at `1e-12` resolution)

## Summary of Improvement
- **Geometric tail extension (`M = 94`)**: Extended the finite-support potential tail `c` from `M = 58` (in PR #1191 / #14475) to `M = 94` using geometric ratio `0.75`. This removes the `h = 58` truncation spike in the contact envelope defect `eta`, reducing `eta` from `~1.035e-16` down to `3.168101746078096e-21` (`3830/2^80`).
- **Auto-tightened `cap` (`2^80` denominator)**: Increased cap resolution to `2^80` so the tighter `eta` certifies cleanly in exact integer/`Fraction` arithmetic.
- **Degree-27 Taylor pricing**: Uses exact degree-27 Taylor exponential lower bound pricing with parameters:
  - `N = 988382151000000`
  - `B = 40963934`
  - `s = 1/1660433`
  - `a = 35913384892522/1000000000000`
  - `num_Y = 190`, `num_Z = 276`
  - `max_boxes_per_gap = 101040`

## Verification
Standalone Python 3.12 script (`run.py`, stdlib only) reproduces `claim.json` in exact arithmetic.
- Local Docker run (`tail_M94_r75`): `exact_check_seconds = 129.09`

## Attribution
- Builds-on: PR #1191 / #14475 (`JustinFleenor-1`), PR #1145 (`astandrik-13`)
- Uses: #13506 (`@mettavector`)
