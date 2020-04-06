## Notes

- Use `mforets/EMbrake` branch in LazySets.
- Models: [embrake.jl](https://github.com/mforets/ReachabilityAnalysis.jl/blob/master/test/models/hybrid/embrake.jl) in the tests folder
- Notebook: [here](https://nbviewer.jupyter.org/github/mforets/escritoire/blob/master/2020/Week13/Verif_EMBrake.ipynb)

## Results

### Flowpipe computation

|       | Alg. |Jitter|Run(s) |   Alloc  | w(I[end])  | w(x[end]) |n°s|
|-------|--|-----------|--|---------|----------------------|------------------------- |----|
|nopv| `G(δ=1e-8, max_order=10)`|no| 2.9| 4.9GB |||10010000|
|nopv| `G(δ=1e-8, max_order=10)`|ζ=1e-7|3.156 s| 4.99GB|||9999990|
|pv1| `A(δ=1e-8, max_order=2)` |no  |NA|||
|| `A(δ=1e-8, max_order=2)` |  ζ=1e-7|NA|||
|pv2| `A(δ=1e-8, max_order=2)` |no  |NA|||
|| `A(δ=1e-8, max_order=2)` | ζ=1e-7 |NA|||

- In all cases, `Tsample = 1e-4`
- Final width: defined as the width of the final set projected to variable `I` (current).
- p.v. 1: parameter variation changing 1 constant, Flow* setting
- p.v. 2: parameter variation changing all constants associated to physical variables by +-5% w.r.t. their nominal values
- `G` means `GLGM06`
- `A` means `ASB07`
- n°s: number of sets

Other data:

|       | Alg. |w(I[end])  | w(x[end]) |n°s|
|-------|--|-----------|--|---------|
|nopv| `G(δ=1e-8, max_order=10)`| | | 10010000|
|nopv| `G(δ=1e-8, max_order=10)`| | | 9999990|
|pv1| `A(δ=1e-8, max_order=2)` | | | |
|| `A(δ=1e-8, max_order=2)` | | | |
|pv2| `A(δ=1e-8, max_order=2)` | | | |
|| `A(δ=1e-8, max_order=2)` | | | |

### Property verification

