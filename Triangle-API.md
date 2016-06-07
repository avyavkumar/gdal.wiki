```
class CPL_DLL OGRTriangle : public OGRPolygon
{
  public:
    OGRTriangle();
    OGRTriangle(const OGRPoint &p, const OGRPoint &q, const OGRPoint &r);
    OGRTriangle(const OGRTriangle &other);
    OGRTriangle& operator=(const OGRTriangle& other);
    virtual ~OGRTriangle();
    const char *getGeometryName() const;
    virtual OGRwkbGeometryType getGeometryType() const;

    // IWks Interface
    virtual int WkbSize() const;
    virtual OGRErr importFromWkb( unsigned char *, int = -1, OGRwkbVariant=wkbVariantOldOgc );
    virtual OGRErr exportToWkb( OGRwkbByteOrder, unsigned char *, OGRwkbVariant=wkbVariantOldOgc ) const;
    virtual OGRErr importFromWkt( char ** );
    virtual OGRErr exportToWkt( char ** ppszDstText, OGRwkbVariant=wkbVariantOldOgc ) const;

    // New methods interfaced through SFCGAL or rewritten from OGRPolygon/OGRCurvePolygon/OGRGeometry
    virtual OGRGeometry *Boundary() const CPL_WARN_UNUSED_RESULT;
    virtual double Distance3D(const OGRGeometry *poOtherGeom) const;
    virtual OGRErr       Centroid( OGRPoint * poPoint ) const;
    virtual OGRBoolean  IsSimple() const;
    virtual OGRBoolean  IsRing() const;
    virtual OGRErr addRing	(OGRCurve *poNewRing);
    virtual OGRErr      PointOnSurface( OGRPoint * poPoint ) const;
    virtual OGRGeometry *Polygonize() const CPL_WARN_UNUSED_RESULT;
    virtual OGRGeometry *SymDifference( const OGRGeometry *poOtherGeom) const CPL_WARN_UNUSED_RESULT;
    virtual OGRBoolean  Touches( const OGRGeometry * ) const;
    virtual double      get_Area() const;
};
```