## Notes

- Use `mforets/EMbrake` branch in LazySets.
- Models: [embrake.jl](https://github.com/mforets/ReachabilityAnalysis.jl/blob/master/test/models/hybrid/embrake.jl) in the tests folder
- Notebook: [here](https://nbviewer.jupyter.org/github/mforets/escritoire/blob/master/2020/Week13/Verif_GLGM06.ipynb)

## Results

### Flowpipe computation

|       | Alg. |Jitter|Runtime(s) |   Allocs(GB)  | w(I[end])  | w(x[end]) |n°s|
|-------|--|-----------|--|---------|----------------------|------------------------- |----|
|no pv| `G(δ=1e-8)`|No| 6.2| 4.9 |||10010000|
|pv 1| `A(δ=1e-8)` |  ||||
|| `A(δ=1e-8)` |  ||||
|pv 2| `A(δ=1e-8)` |  ||||
|| `A(δ=1e-8)` |  ||||

- In all cases, `Tsample = 1e-4`
- Final width: defined as the width of the final set projected to variable `I` (current).
- p.v. 1: parameter variation changing 1 constant, Flow* setting
- p.v. 2: parameter variation changing all constants associated to physical variables by +-5% w.r.t. their nominal values
- `G` means `GLGM06`
- `A` means `ASB07`
- n°s: number of sets

### Property verification

