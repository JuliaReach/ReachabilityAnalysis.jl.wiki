Reference:

- :muscle: : the method is *robust*
- :racehorse:  : the method is *efficient*

## INT

Disjointness check:

|  | Interval | HalfSpace | Hyplerplane |
|---|----------|-----------|-------------|
|Interval | :muscle:, :racehorse:  [code](https://github.com/JuliaReach/ReachabilityAnalysis.jl/blob/master/src/Flowpipes/setops.jl#L422) | :muscle:, :racehorse:    [code](https://github.com/JuliaReach/ReachabilityAnalysis.jl/blob/master/src/Flowpipes/setops.jl#L427)     |   :wrench:  requires [#2115](https://github.com/JuliaReach/LazySets.jl/issues/2115)  [code](https://github.com/JuliaReach/ReachabilityAnalysis.jl/blob/master/src/Flowpipes/setops.jl#L440)     |

Concrete intersection:

|  | Interval | HalfSpace | Hyplerplane |
|---|----------|-----------|-------------|
|Interval |   |         |            |

## BOX

Disjointness check:

|  | Hyperrectangle | HalfSpace | Hyplerplane | Polyhedron |
|---|----------|-----------|-------------|-----------------|
|Hyperrectangle |  |          |        | |

Concrete intersection:

|  | Hyperrectangle | HalfSpace | Hyplerplane | Polyhedron |
|---|----------|-----------|-------------|-----------------|
|Hyperrectangle |   |         |            |   |

## GLGM06

Disjointness check:

|  | Zonotope | HalfSpace | Hyplerplane | Polyhedron|
|---|----------|-----------|-------------|---------|
|Hyperrectangle |  |          |        |           |

Concrete intersection:

|  | Zonotope | HalfSpace | Hyplerplane | Polyhedron |
|---|----------|-----------|-------------|----------|
|Zonotope |   |         |            | |

Template intersection:

|  | Zonotope | HalfSpace | Hyplerplane | Polyhedron |
|---|----------|-----------|-------------|-----------|
|Zonotope |   |         |            | |

## References

- http://www-ljk.imag.fr/membres/Antoine.Girard/Publications/hscc2008b.pdf