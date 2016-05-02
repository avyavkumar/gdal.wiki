# Google Summer of Code, 2016

### Topic
Introduce Triangulated Surface, Polyhedral Surface and Triangle API in the OGRGeometry core and implement their support in OGR drivers for GDAL

### Abstract 
The current OGR core doesn't include three geometries according to OGC standards - Triangular Irregular Networks, Polyhedral Surfaces and Triangles. The work done addresses the addition of the same in OGR core as well as the introduction of support in existing OGR drivers for these geometries.

### Timeline

| Time Period   | Task |
| ------------- | ------------- |
| 23-30 May     | Begin work on the implementation of OGRTriangle  |
| Till 6 June   | Complete API of OGRTriangle; construct a SWIG binding; test with ogrtest/gdaltest  |
| Till 6 June   | Complete API of OGRTriangle; construct a SWIG binding; test with ogrtest/gdaltest  |
| Till 6 June   | Complete API of OGRTriangle; construct a SWIG binding; test with ogrtest/gdaltest  |
| Till 6 June   | Complete API of OGRTriangle; construct a SWIG binding; test with ogrtest/gdaltest  |


###### 
###### 7-13 June            Begin work on the implementation of OGRPolyhedralSurface
###### 14-20 June           Finish API of OGRPolyhedralSurface; build a SWIG binding and write tests
###### 21-27 June           Begin work on the implementation of OGRTriangulatedSurface
###### 28 June - 4 July     Complete API of OGRTriangulatedSurface; construct SWIG bindings; pass tests
###### 5-11 July            Research further, modify and re-write Shapefile 
###### 12-18 July           Research further, modify and re-write PostGIS
###### 19-25 July           Research further, modify and re-write DXF
###### 26 July - 1 August   Research further, modify and re-write GML
###### 2-8 August           Clean up, start testing drivers
###### 9-15 August          Finish the testing of drivers and move on to documentation
###### 16-23 August         Finish documentation and make a RFC