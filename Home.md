_NB: Please install the GitHub with MathJax browser extension for correct visualisation of formulas in this wiki._

# What is GoTools?
GoTools is the group name of many interdependent C++ software modules developed by the geometry group at [SINTEF Digital, Department of Mathematics and Cybernetics](https://www.sintef.no/en/information-and-communication-technology-ict/applied-mathematics/). Most of the functionality is related to geometry, and in particular spline representations of geometry. Over the years, GoTools software has been developed for a range of different applications in many different projects. 

## Functionality
GoTools functionality is distributed across the following GoTools modules.
* **gotools-core**. A few key modules are used by almost all the others; these have been grouped together in GoTools Core.
  * **[[geometry|Module: Geometry]]**: Classes and functionality for representing, storing and manipulating parameterized geometrical objects.
  * **[[creators|Module: Creators]]**: Functionality for generating curves and surfaces by approximation, blending, etc.
  * **[[tesselator|Module: Tesselator]]**: Functionality for making tesselations of geometry entities.
  * **[[utils|Module: Utils]]**: General, low-level functionality.
* **[[compositemodel|Module: CompositeModel]]**. Representation, as one unit, of a surface set, including topological entities and operations on a set of surfaces.
* **[[implicitization|Module: Implicitization]]**. Approximation of spline curves and surfaces by implicitly defined algebraic entities.
* **[[igeslib|Module: IGESlib]]**. Read from and write to the Initial Graphics Exchange Specification (IGES) format.
* **[[intersections|Module: Intersections]]**. An object oriented library for finding intersections of geometric objects like spline curves and surfaces. The library handles singular surfaces and singular and near singular intersections.
* **[[isogeometric_model|Module: IsogeometricModel]]**. Tools related to isogeometric analysis.
* **[[lrsplines2D|Module: LRSplines2D]]**. Classes and tools for locally refineable spline (LR-spline) surfaces.
* **[[parametrization|Module: Parametrization]]**. Compute reasonable parametrizations for discrete geometrical objects.
* **[[qualitymodule|Module: QualityModule]]**. A set of tools to check the quality of CAD models.
* **[[topology|Module: Topology]]**. Adjacency analysis for surface sets.
* **[[trivariate|Module: Trivariate]]**. Spline volumes and elementary volumes, including some creation methods.
* **[[trivariatemodel|Module: TrivariateModel]]**. A volume model including topology and some operations on the model.
* **[[viewlib|Module: ViewLib]]**. A utility viewer to visualize curves and surfaces.

In addition GoTools depends on the following libraries, which are included for convenience:
* [**SISL**](http://www.sintef.no/projectweb/geometry-toolkits/sisl/): SINTEF's spline library, available with GPL license.
* [**TTL**](http://www.sintef.no/Projectweb/Geometry-Toolkits/TTL): SINTEF's a generic triangulation library, available with GPL license.
* [**newmat**](http://www.robertnz.net/): Robert Davies' library for matrix operations, available with a permissive license.

# License
GoTools is offered with the [GNU Affero General Public License version 3](http://www.gnu.org/licenses/agpl-3.0.html). Alternatively, you can be released from the requirements of the license by purchasing a commercial license. Buying such a license is mandatory as soon as you develop commercial activities involving the GoTools library without disclosing the source code of your own applications.

# Other resources
* [Old Doxygen documentation](http://www.sintef.no/globalassets/upload/ikt/9011/geometri/gotools_core/gotools_core_doc/index.html)
* [Old GoTools website](http://www.sintef.no/projectweb/geometry-toolkits/gotools/)
