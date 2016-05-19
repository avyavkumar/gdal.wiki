```
#include "ogr_geometry.h"
#include "ogr_sfcgal.h"
#include <vector.h>
#include "ogr_p.h"

// TO BE INCORPORATED IN ogr_geometry.h
// Included in an external file for the sake of readability

class CPL_DLL OGRPolyhedralSurface : public OGRSurface
{
  private:
    int nSurfaces;
    std::vector<OGRCurvePolygon> Polygons;

  protected:
    friend class OGRPolygon;
    friend class OGRCurvePolygon;
    virtual OGRBoolean  isCompatibleSubType( OGRwkbGeometryType ) const;

  public:
    OGRPolyhedralSurface();
    OGRPolyhedralSurface(const OGRPolyhedralSurface &poGeom);
    virtual ~OGRPolyhedralSurface();

    OGRBoolean  Is3D() const { return flags & OGR_G_3D; }
    OGRBoolean  IsMeasured() const { return flags & OGR_G_MEASURED; }

    // SFCGAL interface methods
    // The interface mechanism is handled through WKT. An OGR WKT is passed as a parameter to
    // Geometry *SFCGAL::detail::io::WktReader::readGeometry() and a corresponding SFCGAL::Geometry is derived.
    // This is used in all the algorithms which act as a wrapper for SFCGAL.
    // If the resultant geometry is modified in any way, get the WKT of the geometry by using the method
    // std::string SFCGAL::Geometry::asText	(const int& numDecimals = -1) within the calling function.
    // To convert back to OGR, the WKT of the SFCGAL::Geometry is passed as a parameter to
    // virtual OGRErr importFromWkt( char ** ) and an OGRGeometry is returned
    virtual OGRErr exportToSFCGAL (char **, void*) const CPL_WARN_UNUSED_RESULT;

    // Need to throw an error if these are interfaced via OGRPolyhedralSurface
    // Need to make them virtual in OGRGeometry
    static GEOSContextHandle_t createGEOSContext();
    static void freeGEOSContext(GEOSContextHandle_t hGEOSCtxt);
    virtual GEOSGeom exportToGEOS(GEOSContextHandle_t hGEOSCtxt) const CPL_WARN_UNUSED_RESULT;

    // IWks Interface
    virtual int WkbSize() const;
    virtual OGRErr importFromWkb( unsigned char *, int=-1, OGRwkbVariant=wkbVariantOldOgc );
    virtual OGRErr exportToWkb( OGRwkbByteOrder, unsigned char *, OGRwkbVariant=wkbVariantOldOgc ) const;
    virtual OGRErr importFromWkt( char ** );
    virtual OGRErr exportToWkt( char ** ppszDstText, OGRwkbVariant=wkbVariantOldOgc ) const;

    virtual void getEnvelope(OGREnvelope * psEnvelope) const = 0;
    virtual void getEnvelope(OGREnvelope3D * psEnvelope) const = 0;

    // These methods are either (a) inherited from OGRGeometry and are re-written to ensure compatibility with the new
    // OGRPolyhedralSurface or (b) written in OGRGeometry on top of GEOS; hence need to remove the GEOS binding in
    // OGRPolyhedralSurface and bind it with SFCGAL instead
    virtual OGRGeometry *Boundary () const;
    virtual OGRErr Centroid (OGRPoint *poPoint) const;
    virtual OGRGeometry *ConvexHull () const;
    virtual OGRBoolean Crosses (const OGRGeometry *poOtherGeom) const;
    virtual OGRGeometry *DelaunayTriangulation (double dfTolerance, int bOnlyEdges);
    virtual OGRGeometry *Difference (const OGRGeometry *poOtherGeom) const;
    virtual OGRBoolean Disjoint (const OGRGeometry *poOtherGeom) const;
    virtual OGRGeometry *getBoundary () const;
    virtual OGRGeometry *Intersection (const OGRGeometry *poOtherGeom) const;
    virtual OGRBoolean IsValid () const;
    virtual OGRBoolean Overlaps (const OGRGeometry *poOtherGeom) const;
    virtual OGRGeometry *Polygonize () const;
    virtual OGRGeometry *Simplify (double dTolerance) const;
    virtual OGRGeometry *SimplifyPreserveTopology (double dTolerance) const;
    virtual OGRGeometry *SymDifference (const OGRGeometry *poOtherGeom) const;
    virtual OGRBoolean Touches (const OGRGeometry *poOtherGeom) const;
    virtual OGRGeometry *Union (const OGRGeometry *poOtherGeom) const;
    virtual OGRGeometry *UnionCascaded () const;
    virtual OGRBoolean Within (const OGRGeometry *poOtherGeom) const;

    // Apart from the above functions (some of them can be bound with SFCGAL), other API which is exposed from SFCGAL
    // The bulk of the methods which can be ideally interfaced are already-rewritten above when we remove the GEOS bindings
    // and expose them through OGR
    OGRErr AddPolygon(const OGRCurvePolygon &poPolygon);
    virtual float distance3D(const OGRGeometry &poGeom);
    virtual float distance(const OGRGeometry &poGeom);
};
```