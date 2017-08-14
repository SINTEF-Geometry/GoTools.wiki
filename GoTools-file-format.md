# The GoTools file format (.g2) for geometry entities

The following geometry entities have read and write functionality using the
g2-format:

*  `SplineCurve`, entity code = 100
*  `CurveOnSurface`, entity code = 110
*  `Line`, entity code = 120
*  `Circle`, entity code = 130
*  `Ellipse`, entity code = 140
*  `BoundedCurve`, entity code = 150
*  `Hyperbola`, entity code = 160
*  `Parabola`, entity code = 170
*  `SplineSurface`, entity code = 200
*  `BoundedSurface`, entity code = 210
*  `SurfaceOnVolume`, entity code = 211
*  `GoBaryPolSurface`, entity code = 220
*  `GoHBSplineParamSurface`, entity code = 230
*  `CompositeSurface`, entity code = 240
*  `Plane`, entity code = 250
*  `Cylinder`, entity code = 260
*  `Sphere`, entity code = 270
*  `Cone`, entity code = 280
*  `Torus`, entity code = 290
*  `SurfaceOfRevolution`, entity code = 291
*  `Disc`, entity code = 292
*  `LRSplineSurface`, entity code = 293
*  `TSplineSurface`, entity code = 294
*  `Go3dsObject`, entity code = 300
*  `GoHeTriang`, entity code = 310
*  `GoSdTriang`, entity code = 320
*  `GoQuadMesh`, entity code = 330
*  `GoHybridMesh`, entity code = 340
*  `ParamTriang`, entity code = 350
*  `GoVrmlGeometry`, entity code = 360
*  `PointCloud`, entity code = 400
*  `LineCloud`, entity code = 410
*  `GoTriangleSets`, entity code = 500
*  `RectGrid`, entity code = 510
*  `SplineVolume`, entity code = 700
*  `Parallelepiped`, entity code = 720
*  `SphereVolume`, entity code = 721
*  `CylinderVolume`, entity code = 722
*  `ConeVolume`, entity code = 723
*  `TorusVolume`, entity code = 724

In the following the file format corresponding to most of the entities listed above will be described. Note that the g2-file format is a simple format that does not support pointers. Thus, duplication of information may occur.

## The object header
All geometry entities are preceeded by the object `ObjectHeader` in a stream, which contains information about the class type of the geometry object to follow and the version number of the file format. 
The format of the header is as follows:
* _class type_. The entity code given in the list above.
* _major version_. Always 1.
* _minor version_. Always 0.
* _auxillerary data_. 0 if the default colour is chosen, 4 if the  rgb-colour code is chosen. In the latter case, the entity is followed by 4 integer digits between 0 and 255 giving the colours red, green and blue and the xxx.
