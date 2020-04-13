## INT

Disjointness check:

|  | Interval | HalfSpace | Hyplerplane |
|---|----------|-----------|-------------|
|Interval | :muscle:, :racehorse:   | :muscle:, :racehorse:         |   :wrench:  requires [#2115](https://github.com/JuliaReach/LazySets.jl/issues/2115)      |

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