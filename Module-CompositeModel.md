# Summary
This module contains tools for representing composite models.

[[images/B-rep-solid.png]]

_Topological structures for a boundary-represented solid, with corresponding GoTools shown in parentheses_

[[images/CompositeModel-inheritance-tree.png]]

_The `CompositeModel` inheritance tree_

# Dependencies
This module depends on the following GoTools modules:
- GoTools Core
- [[Implicitization|Module Implicitization]]
- [[Intersections|Module Intersections]]
- [[Parametrization|Module Parametrization]]
- [[Igeslib|Module Igeslib]]
- [[Topology|Module Topology]]

In addition it depends on the following modules external to GoTools:
* [SISL](http://www.sintef.no/projectweb/geometry-toolkits/sisl/): SINTEF's spline library, available with GPL license.
* [TTL](http://www.sintef.no/Projectweb/Geometry-Toolkits/TTL): SINTEF's a generic triangulation library, available with GPL license.
* [newmat](http://www.robertnz.net/): Robert Davies' library for matrix operations, available with a permissive license.

# Resources
* Vibeke Skytt, Gang Xu, Bernard Mourrain, [First version of isogeometric analysis framework library](http://www-sop.inria.fr/members/Gang.Xu/English/paper/exciting_03.pdf)