## Notes

- Use `mforets/EMbrake` branch in LazySets.
- Model: 

## Results

### Flowpipe computation

|       | Alg. |Jitter|Runtime(s) |   Allocs(GB)  | width(I[end])  | width(x[end]) |
|-------|--|-----------|--|---------|----------------------|------------------------- |
|No p.v.| `GLGM06(δ=1e-8)`|No| |  |||
|p.v. 1| `ASB07(δ=1e-8)` |  |||
|p.v. 2| `ASB07(δ=1e-8)` |  |||

- In all cases, `Tsample = 1e-4`
- Final width: defined as the width of the final set projected to variable `I` (current).
- p.v. 1: parameter variation changing 1 constant, Flow* setting
- p.v. 2: parameter variation changing all constants associated to physical variables by +-5% w.r.t. their nominal values

### Property verification

