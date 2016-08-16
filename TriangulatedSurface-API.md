```
class CPL_DLL OGRTriangulatedSurface : public OGRPolyhedralSurface
{
  public:
    OGRTriangulatedSurface();
    OGRTriangulatedSurface(const OGRTriangulatedSurface &other);
    ~OGRTriangulatedSurface();

    OGRTriangulatedSurface& operator=(const OGRTriangulatedSurface& other);
    virtual const char *getGeometryName() const;
    virtual OGRwkbGeometryType getGeometryType() const;

    // IWks Interface
    virtual int WkbSize() const;
    virtual OGRErr importFromWkb(unsigned char *, int = -1, OGRwkbVariant=wkbVariantOldOgc);
    virtual OGRErr exportToWkb(OGRwkbByteOrder, unsigned char *, OGRwkbVariant=wkbVariantOldOgc) const;
    virtual OGRErr importFromWkt(char **);
    virtual OGRErr exportToWkt(char ** ppszDstText, OGRwkbVariant=wkbVariantOldOgc) const;

    virtual OGRGeometry *clone() const;
    virtual OGRErr addGeometry( const OGRGeometry * );
    virtual OGRErr addGeometryDirectly(OGRGeometry *poNewGeom);
    OGRMultiPolygon* CastToMultiPolygon();
};
```