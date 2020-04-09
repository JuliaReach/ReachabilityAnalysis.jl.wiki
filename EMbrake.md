## Notes

- Use `mforets/RA` branch in LazySets.
- Models: [embrake.jl](https://github.com/mforets/ReachabilityAnalysis.jl/blob/master/test/models/hybrid/embrake.jl) in the tests folder
- Notebook: [Verif_EMBrake](https://github.com/mforets/escritoire/blob/master/2020/Week14/Verif_EMBrake.ipynb)

## Results

### Flowpipe computation

|       | Alg. |Jitter|Run(s) |   Alloc  | 
|-------|--|-----------|--|---------|
|nopv| `GLGM06(δ=1e-8, max_order=3)`|no| 4.7| 4.9GB |
|nopv| `GLGM06(δ=1e-8, max_order=3)`|ζ=1e-7|4.64 s| 4.99GB|
|pv1| `ASB07(δ=1e-8, max_order=3)` |no  |NA||
|| `ASB07(δ=1e-8, max_order=3)` |  ζ=1e-7|NA||
|pv2| `ASB07(δ=1e-8, max_order=3)` |no  |NA||
|| `ASB07(δ=1e-8, max_order=3)` | ζ=1e-7 |NA||

- In all cases, `Tsample = 1e-4`
- Final width: defined as the width of the final set projected to variable `I` (current).
- p.v. 1: parameter variation changing 1 constant, Flow* setting
- p.v. 2: parameter variation changing all constants associated to physical variables by +-5% w.r.t. their nominal values
- `G` means `GLGM06`
- `A` means `ASB07`
- n°s: number of sets

Other data:

|       | Alg. |Jitter|w(I[end])  | w(x[end]) |n°s|
|-------|--|-------|----|--|---------|
|nopv| `GLGM06(δ=1e-8, max_order=3)`|no|1.369| 7.34e-5| 10010000|
|nopv| `GLGM06(δ=1e-8, max_order=3)`|ζ=1e-7| 28.6 | 1.5e-3| 9999990|
|pv1| `ASB07(δ=1e-8, max_order=3)` |no| | | |
|| `ASB07(δ=1e-8, max_order=3)` | ζ=1e-7|| | |
|pv2| `ASB07(δ=1e-8, max_order=3)` |no| | | |
|| `ASB07(δ=1e-8, max_order=3)` |ζ=1e-7 || | |

### Property verification




### Past commit of RA for ASB07 with parameter variation

https://github.com/JuliaReach/ReachabilityAnalysis.jl/commit/8978e8e0064b960c74c71dbe5c3c5200fffeb90e
$ git checkout 8978e8e0064b960c74c71dbe5c3c520

Code:

```julia
using ReachabilityAnalysis
using ReachabilityAnalysis: solve_hybrid
using SparseArrays
```