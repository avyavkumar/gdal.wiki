# Google Summer of Code, 2016

### Contents
* [Topic](https://github.com/avyavkumar/gdal/wiki#topic)
* [Abstract](https://github.com/avyavkumar/gdal/wiki#abstract)
* [Motivation](https://github.com/avyavkumar/gdal/wiki#motivation)
* [Timeline](https://github.com/avyavkumar/gdal/wiki#timeline)
* [APIs Proposed](https://github.com/avyavkumar/gdal/wiki#apis-proposed)
* [Details of Work Done](https://github.com/avyavkumar/gdal/wiki#details-of-work-done)
* [Git Branches](https://github.com/avyavkumar/gdal/wiki#git-branches)
* [List of Commits](https://github.com/avyavkumar/gdal/wiki#list-of-commits)
* [Link to the Pull Request](https://github.com/avyavkumar/gdal/wiki/Home/_edit#link-to-the-pull-request)
* [RFC](https://github.com/avyavkumar/gdal/wiki#link-to-the-rfc)

***


### Topic
Introduce Triangulated Surface, Polyhedral Surface and Triangle API in the OGRGeometry core and implement their support in OGR drivers for GDAL

***


### Abstract 
The current OGR core doesn't include three geometries according to OGC standards - Triangular Irregular Networks, Polyhedral Surfaces and Triangles. The work done addresses the addition of the same in OGR core as well as the introduction of support in existing OGR drivers for these geometries.

***


### Motivation
As of now, the [OGRGeometry](http://www.gdal.org/classOGRGeometry.html) class [the base class from which all the subtypes are derived] is limited to OGRCompoundCurve, OGRCircularString, OGRLinearRing, OGRMultiLineString, OGRMultiPoint, OGRMultiPolygon, OGRMultiCurve, OGRSimpleCurve, OGRCurvePolygon and OGRPolygon. According to the standard mentioned by OGC 06-103r4, OGR still lacks proper implementation for a PolyhedralSurface, Triangle and TriangulatedSurface. This is correspondingly reflected in drivers provided by OGR. Another aspect of implementing a suitable API for the said geometries in the core is that it will help OGR progress further in the introduction of drivers, such as CityGML which heavily utilise such network based geometries. Proper implementation of OGR's 3D geometries would also bring closer interoperability with PostGIS-based 3D functions.

***


### Timeline
The timeline is split into two distinct periods - the initial period will be devoted to completing and testing the API functionality and the latter will be involved in modifying select drivers in OGR core. Testing of drivers and an RFC mentioning these changes will follow subsequently. For the complete timeline, click [here](https://github.com/avyavkumar/gdal/wiki/Timeline). 

***


### APIs Proposed 
The APIs that will be incorporated are listed below - 

* [Triangle API](https://github.com/avyavkumar/gdal/wiki/Triangle-API)
* [PolyhedralSurface API](https://github.com/avyavkumar/gdal/wiki/PolyhedralSurface-API)
* [TriangulatedSurface API](https://github.com/avyavkumar/gdal/wiki/TriangulatedSurface-API)

To see the modified class diagram, click [here](https://www.dropbox.com/sh/4imwketk6b6ttmh/AAD9wPGn1NTONSFep0b1C7SMa/class-diagram.png?dl=0).
***


### Details of Work Done 
The stuff completed by me per week is listed below - 
* [Community Bonding Period](https://github.com/avyavkumar/gdal/wiki/Community-Bonding-Period)
* [[ Week I ] Wrote the Triangle API](https://github.com/avyavkumar/gdal/wiki/%5B-Week-I-%5D-Wrote-the-Triangle-API)
* [[ Week II ] Integration of SFCGAL and building the API into OGR](https://github.com/avyavkumar/gdal/wiki/%5B-Week-II-%5D-Integration-of-SFCGAL-and-building-the-API-into-OGR)
* [[ Week III ] Completion of Triangle API and start of PolyhedralSurface API](https://github.com/avyavkumar/gdal/wiki/%5BWeek-III%5D-Completion-of-Triangle-API-and-start-of-PolyhedralSurface-API)
* [[ Week IV ] Completion of PolyhedralSurface API](https://github.com/avyavkumar/gdal/wiki/%5BWeek-IV%5D-Completion-of-PolyhedralSurface-API)
* [[ Week V ] Completion of TriangulatedSurface API](https://github.com/avyavkumar/gdal/wiki/%5BWeek-V%5D-Completion-of-TriangulatedSurface-API)
* [[ Week VI ] Completion of PostGIS integration](https://github.com/avyavkumar/gdal/wiki/%5B-Week-VI-%5D-Completion-of-PostGIS-integration)
* [[ Week VII ] Completion of Shapefile driver](https://github.com/avyavkumar/gdal/wiki/%5B-Week-VII-%5D-Completion-of-Shapefile-driver)
* [[ Week VIII ] Completion of GML driver](https://github.com/avyavkumar/gdal/wiki/%5B-Week-VIII-%5D-Completion-of-GML-driver)
* [[ Week IX ] Testing of all major drivers written so far](https://github.com/avyavkumar/gdal/wiki/%5B-Week-IX-%5D-Testing-of-all-major-drivers-written-so-far)
* [[ Week X ] Completion of DXF driver](https://github.com/avyavkumar/gdal/wiki/%5B-Week-X-%5D-Completion-of-DXF-driver)
* [[ Week XI ] Completion of DXF changes and Documentation](https://github.com/avyavkumar/gdal/wiki/%5BWeek-XI%5D-Completion-of-DXF-changes-and-Documentation)

***

### Git Branches
The branches that I'm working on are as follows - 

|Build System | Branch   | Travis Build |
| ------------- | ------------- | ------------- |
| Ubuntu 12.04 LTS | [Trunk Branch](https://github.com/avyavkumar/gdal/tree/gsoc-trunk-branch) | ![Build Status](https://travis-ci.org/avyavkumar/gdal.svg?branch=gsoc-trunk-branch)
| Ubuntu 12.04 LTS |[TriangulatedSurface API](https://github.com/avyavkumar/gdal/tree/gsoc-triangulatedsurface) | ![Build Status](https://travis-ci.org/avyavkumar/gdal.svg?branch=gsoc-triangulatedsurface) |
| Ubuntu 12.04 LTS | [Triangle API](https://github.com/avyavkumar/gdal/tree/gsoc-triangle) | ![Build Status](https://travis-ci.org/avyavkumar/gdal.svg?branch=gsoc-triangle)  |
| Ubuntu 12.04 LTS |[PolyhedralSurface API](https://github.com/avyavkumar/gdal/tree/gsoc-polyhedralsurface) | ![Build Status](https://travis-ci.org/avyavkumar/gdal.svg?branch=gsoc-polyhedralsurface) | 
| Ubuntu 12.04 LTS |[Drivers](https://github.com/avyavkumar/gdal/tree/gsoc-drivers) | ![Build Status](https://travis-ci.org/avyavkumar/gdal.svg?branch=gsoc-drivers) |
| Ubuntu 12.04 LTS |[Documentation](https://github.com/avyavkumar/gdal/tree/gsoc-documentation) | ![Build Status](https://travis-ci.org/avyavkumar/gdal.svg?branch=gsoc-documentation) |

For more details - check out the complete log of [TRAVIS builds of all branches](https://travis-ci.org/avyavkumar/gdal/branches)
 
***

### List of commits 

* [Triangle API](https://github.com/avyavkumar/gdal/commits/gsoc-triangle?author=avyavkumar)
* [PolyhedralSurface API](https://github.com/avyavkumar/gdal/commits/gsoc-polyhedralsurface?author=avyavkumar) 
* [TriangulatedSurface API](https://github.com/avyavkumar/gdal/commits/gsoc-triangulatedsurface?author=avyavkumar)
* [Drivers](https://github.com/avyavkumar/gdal/commits/gsoc-drivers?author=avyavkumar)
* [Documentation](https://github.com/avyavkumar/gdal/commits/gsoc-documentation?author=avyavkumar)
* [Trunk ](https://github.com/avyavkumar/gdal/commits/gsoc-trunk-branch?author=avyavkumar&page=1)

***

### Link to the Pull Request

The PR can be accessed [here](https://github.com/OSGeo/gdal/pull/146).

***

### Link to the RFC

The official RFC can be accessed [here](https://trac.osgeo.org/gdal/wiki/rfc64_triangle_polyhedralsurface_tin). 