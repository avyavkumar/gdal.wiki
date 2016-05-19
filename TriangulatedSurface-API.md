```
#include "ogr_geometry.h"
#include "ogr_sfcgal.h"
#include <vector.h>
#include "ogr_p.h"

// TO BE INCORPORATED IN ogr_geometry.h
// Included in an external file for the sake of readability

class CPL_DLL OGRTriangulatedSurface : public OGRPolyhedralSurface
{
  private:
    std::vector<OGRTriangle> triangles;

  protected:
    friend class OGRTriangle;
    virtual OGRBoolean isCompatibleSubType(OGRwkbGeometryType) const;

  public:
    OGRTriangulatedSurface();
    OGRTriangulatedSurface(const std::vector<OGRTriangle> &poTriangles);
    TriangulatedSurface(const TriangulatedSurface &poGeom);
    ~TriangulatedSurface();

    // IWks Interface
    virtual int WkbSize() const;
    virtual OGRErr importFromWkb(unsigned char *, int = -1, OGRwkbVariant=wkbVariantOldOgc);
    virtual OGRErr exportToWkb(OGRwkbByteOrder, unsigned char *, OGRwkbVariant=wkbVariantOldOgc) const;
    virtual OGRErr importFromWkt(char **);
    virtual OGRErr exportToWkt(char ** ppszDstText, OGRwkbVariant=wkbVariantOldOgc) const;

    // SFCGAL interface methods
    // The interface mechanism is handled through WKT. An OGR WKT is passed as a parameter to
    // Geometry *SFCGAL::detail::io::WktReader::readGeometry() and a corresponding SFCGAL::Geometry is derived.
    // This is used in all the algorithms which act as a wrapper for SFCGAL.
    // If the resultant geometry is modified in any way, get the WKT of the geometry by using the method
    // std::string SFCGAL::Geometry::asText	(const int& numDecimals = -1) within the calling function.
    // To convert back to OGR, the WKT of the SFCGAL::Geometry is passed as a parameter to
    // virtual OGRErr importFromWkt( char ** ) and an OGRGeometry is returned
    virtual OGRErr exportToSFCGAL (char **, void*) const CPL_WARN_UNUSED_RESULT;

    // Methods interfaced through SFCGAL
    OGRErr AddTriangle (const OGRTriangle &triangle);
    OGRErr AddTriangles(const TriangulatedSurface &other);
    virtual void getEnvelope(OGREnvelope * psEnvelope) const = 0;
    virtual void getEnvelope(OGREnvelope3D * psEnvelope) const = 0;
    virtual OGRGeometry *getBoundary () const;
    int numberTriangles() const { return triangles.size(); };
};
```