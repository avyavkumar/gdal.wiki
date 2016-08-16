```
class CPL_DLL OGRPolyhedralSurface : public OGRSurface
{
  protected:
//! @cond Doxygen_Suppress
    OGRMultiPolygon oMP;
    virtual OGRSurfaceCasterToPolygon      GetCasterToPolygon() const;
    virtual OGRSurfaceCasterToCurvePolygon GetCasterToCurvePolygon() const;
    OGRErr exportToWktInternal (char ** ppszDstText, OGRwkbVariant eWkbVariant, const char* pszSkipPrefix ) const;
//! @endcond

  public:
    OGRPolyhedralSurface();
    OGRPolyhedralSurface(const OGRPolyhedralSurface &poGeom);
    virtual ~OGRPolyhedralSurface();
    OGRPolyhedralSurface& operator=(const OGRPolyhedralSurface& other);

    // IWks Interface
    virtual int WkbSize() const;
    virtual const char *getGeometryName() const;
    virtual OGRwkbGeometryType getGeometryType() const;
    virtual OGRErr importFromWkb( unsigned char *, int=-1, OGRwkbVariant=wkbVariantOldOgc );
    virtual OGRErr exportToWkb( OGRwkbByteOrder, unsigned char *, OGRwkbVariant=wkbVariantOldOgc ) const;
    virtual OGRErr importFromWkt( char ** );
    virtual OGRErr exportToWkt( char ** ppszDstText, OGRwkbVariant=wkbVariantOldOgc ) const;

    // IGeometry methods
    virtual int getDimension() const;

    virtual void empty();

    virtual OGRGeometry *clone() const;
    virtual void getEnvelope(OGREnvelope * psEnvelope) const;
    virtual void getEnvelope(OGREnvelope3D * psEnvelope) const;

    virtual void flattenTo2D();
    virtual OGRErr transform(OGRCoordinateTransformation*);
    virtual OGRBoolean Equals(OGRGeometry*) const;
    virtual double get_Area() const;
    virtual OGRErr PointOnSurface(OGRPoint*) const;

    OGRMultiPolygon* CastToMultiPolygon();
    virtual OGRBoolean hasCurveGeometry(int bLookForNonLinear = FALSE) const;
    virtual OGRErr addGeometry( const OGRGeometry * );
    virtual OGRErr addGeometryDirectly(OGRGeometry *poNewGeom);
    virtual int getNumGeometries();
    virtual OGRGeometry* getGeometry(int i);

    virtual OGRBoolean  IsEmpty() const;
    virtual void setCoordinateDimension( int nDimension );
    virtual void set3D( OGRBoolean bIs3D );
    virtual void setMeasured( OGRBoolean bIsMeasured );
    virtual void swapXY();
    virtual double Distance3D(const OGRGeometry *poOtherGeom) const;
    virtual OGRErr removeGeometry( int iIndex, int bDelete = TRUE );
};
```