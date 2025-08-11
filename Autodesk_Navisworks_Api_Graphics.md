# Graphics Class
**Namespace:** Autodesk.Navisworks.Api



## Properties

### IsDisposed
Gets a value indicating whether the object has been disposed and is no longer available.

**Syntax:**
```csharp
public bool IsDisposed { get; }
```

---

### IsReadOnly
**Syntax:**
```csharp
public override bool IsReadOnly { get; }
```

---

### PolygonTessellationWindingRule
Tessellation winding rule

**Syntax:**
```csharp
public TessellationWindingRule PolygonTessellationWindingRule { get; set; }
```

---

### WindowHeight
Returns height of window.

**Syntax:**
```csharp
public int WindowHeight { get; }
```

---

### WindowWidth
Returns width of window.

**Syntax:**
```csharp
public int WindowWidth { get; }
```

---

## Methods

### Arc
Renders a 2D arc in the XY plane at the current Z depth.

**Syntax:**
```csharp
public void Arc(
	Point2D centre,
	Point2D start,
	Point2D end,
	bool filled
)
```

---

### Arc
Renders a 3D arc.

**Syntax:**
```csharp
public void Arc(
	Point3D center,
	Point3D start,
	Point3D end,
	Vector3D normal,
	bool filled
)
```

---

### BeginComplexPolygon
Begin rendering a complex polygon.

**Syntax:**
```csharp
public void BeginComplexPolygon(
	VertexProperties vertexProperties
)
```

---

### BeginComplexPolygonContour
Begin complex polygon contour.

**Syntax:**
```csharp
public void BeginComplexPolygonContour()
```

---

### BeginModelContext
Begin rendering in the Model Context.

**Syntax:**
```csharp
public void BeginModelContext()
```

---

### BeginPolygon
Begins a convex polygon.

**Syntax:**
```csharp
public void BeginPolygon(
	VertexProperties vertexProperties
)
```

---

### BeginUserContext
Begin rendering in a user-defined context.

**Syntax:**
```csharp
public void BeginUserContext()
```

---

### BeginWindowContext
Begin rendering in the Window Context.

**Syntax:**
```csharp
public void BeginWindowContext()
```

---

### BezierSegment
Renders a 2D segment of a 3rd order Bezier curve.

**Syntax:**
```csharp
public void BezierSegment(
	Point2D start,
	Point2D control,
	Point2D end
)
```

---

### BezierSegment
Renders a 2D segment of a 3rd order Bezier curve.

**Syntax:**
```csharp
public void BezierSegment(
	Point2D start,
	Point2D control,
	Point2D end,
	int resolution
)
```

---

### Bitmap
Renders a registered bitmap

**Syntax:**
```csharp
public void Bitmap(
	int index,
	Point2D origin,
	double alpha
)
```

---

### Bitmap
Renders a registered bitmap

**Syntax:**
```csharp
public void Bitmap(
	int index,
	Point2D origin,
	uint width,
	uint height,
	double alpha
)
```

---

### Blend
Enables or disables blending.

**Syntax:**
```csharp
public void Blend(
	bool blendOn
)
```

---

### CanRenderText2D
Check to see if you can render a given text string with given font info.

**Syntax:**
```csharp
public bool CanRenderText2D(
	TextFontInfo fontInfo,
	string text
)
```

---

### Circle
Renders a 2D circle in the XY plane at the current Z depth.

**Syntax:**
```csharp
public void Circle(
	Point2D centre,
	double radius,
	bool filled
)
```

---

### Circle
Renders a 3D circle in the model space.

**Syntax:**
```csharp
public void Circle(
	Point3D centre,
	Vector3D normal,
	double radius,
	bool filled
)
```

---

### Color
Sets the current render color.

**Syntax:**
```csharp
public void Color(
	Color colorValue,
	double alphaValue
)
```

---

### Cone
Renders a 3D cone.

**Syntax:**
```csharp
public void Cone(
	Point3D start,
	Point3D end,
	double startRadius,
	double endRadius
)
```

---

### Cuboid
Renders a 3D cuboid.

**Syntax:**
```csharp
public void Cuboid(
	Point3D origin,
	Vector3D xVector,
	Vector3D yVector,
	Vector3D zVector,
	bool filled
)
```

---

### Cylinder
Renders a 3D cylinder.

**Syntax:**
```csharp
public void Cylinder(
	Point3D start,
	Point3D end,
	double radius
)
```

---

### DepthMask
Enables or disables depth buffer writing.

**Syntax:**
```csharp
public void DepthMask(
	bool depthMaskOn
)
```

---

### DepthTest
Enables or disables depth testing.

**Syntax:**
```csharp
public void DepthTest(
	bool depthTestOn
)
```

---

### Dispose()()()
Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources.

**Syntax:**
```csharp
public void Dispose()
```

---

### Dispose
**Syntax:**
```csharp
[HandleProcessCorruptedStateExceptionsAttribute]
protected virtual void Dispose(
	bool A_0
)
```

---

### Ellipse
Renders a 2D axis-aligned ellipse in the XY plane at the current Z depth.

**Syntax:**
```csharp
public void Ellipse(
	Point2D centre,
	double xRadius,
	double yRadius,
	bool filled
)
```

---

### Ellipse
Renders a 2D axis-aligned ellipse in the XY plane at the current Z depth.

**Syntax:**
```csharp
public void Ellipse(
	Point2D centre,
	double xRadius,
	double yRadius,
	bool filled,
	int resolution
)
```

---

### EndComplexPolygon
Ends current complex polygon.

**Syntax:**
```csharp
public void EndComplexPolygon()
```

---

### EndComplexPolygonContour
Ends current complex polygon contour.

**Syntax:**
```csharp
public void EndComplexPolygonContour()
```

---

### EndModelContext
End rendering in the Model context.

**Syntax:**
```csharp
public void EndModelContext()
```

---

### EndPolygon
End current convex polygon.

**Syntax:**
```csharp
public void EndPolygon()
```

---

### EndUserContext
End rendering in the User context.

**Syntax:**
```csharp
public void EndUserContext()
```

---

### EndWindowContext
End rendering in the Window Context.

**Syntax:**
```csharp
public void EndWindowContext()
```

---

### Equals
Determines whether the specified object and the current object refer to the same
underlying native object. Returns false if either object has been disposed.

**Syntax:**
```csharp
public override bool Equals(
	Object obj
)
```

---

### Finalize
Allows anObjectto attempt to free resources and perform other cleanup operations before theObjectis reclaimed by garbage collection.

**Syntax:**
```csharp
protected override void Finalize()
```

---

### GetFontMetrics
Returns font metrics.

**Syntax:**
```csharp
public bool GetFontMetrics(
	TextFontInfo fontInfo,
	TextFontMetrics metrics
)
```

---

### GetHashCode
**Syntax:**
```csharp
public override int GetHashCode()
```

---

### GetType
Gets theTypeof the current instance.

---

### Lighting
Enables or disables lighting.

**Syntax:**
```csharp
public void Lighting(
	bool lightingOn
)
```

---

### Line
Renders a 2D line in the XY plane at the current depth.

**Syntax:**
```csharp
public void Line(
	Point2D point1,
	Point2D point2
)
```

---

### Line
Renders a 3D line.

**Syntax:**
```csharp
public void Line(
	Point3D start,
	Point3D end
)
```

---

### LineStipple
Sets the current line stipple mode.

**Syntax:**
```csharp
public void LineStipple(
	int factor,
	ushort pattern
)
```

---

### LineWidth
Sets the current line width.

**Syntax:**
```csharp
public void LineWidth(
	double width
)
```

---

### MemberwiseClone
Creates a shallow copy of the currentObject.

---

### Point
Renders a 2D point in the XY plane at the current depth.

**Syntax:**
```csharp
public void Point(
	Point2D point2D
)
```

---

### Point
Renders a 3D point.

**Syntax:**
```csharp
public void Point(
	Point3D point3D
)
```

---

### Polyline2D
Renders a 2D polyline in the XY plane at the current depth.

**Syntax:**
```csharp
public void Polyline2D(
	Point2DList points
)
```

---

### Polyline3D
Renders a 3D polyline.

**Syntax:**
```csharp
public void Polyline3D(
	Point3DList points
)
```

---

### Rectangle
Renders a 2D rectangle in the XY plane at the current Z depth.

**Syntax:**
```csharp
public void Rectangle(
	Point2D bottomLeft,
	Point2D topRight,
	bool filled
)
```

---

### Rectangle
Renders a 3D rectangle.

**Syntax:**
```csharp
public void Rectangle(
	Point3D origin,
	Vector3D xVector,
	Vector3D yVector,
	bool filled
)
```

---

### SetTexture
Set texture image index.

**Syntax:**
```csharp
public void SetTexture(
	int imageId
)
```

---

### Sphere
Renders a 3D sphere.

**Syntax:**
```csharp
public void Sphere(
	Point3D center,
	double radius
)
```

---

### Text2D
Renders 2D text.Text is rendered in 2D as bitmaps. It always faces the viewer.

**Syntax:**
```csharp
public void Text2D(
	TextFontInfo fontInfo,
	string text,
	Point2D origin,
	int offsetX,
	int offsetY
)
```

---

### Text2DExtents
Returns the extents of 2D text.

**Syntax:**
```csharp
public TextExtents2D Text2DExtents(
	TextFontInfo fontInfo,
	string text
)
```

---

### TextureCoordinate
Specifies texture co-ordinate for next polygon vertex.

**Syntax:**
```csharp
public void TextureCoordinate(
	Point2D coordinate
)
```

---

### ToString
**Syntax:**
```csharp
public override string ToString()
```

---

### Triangle
Renders a 2D triangle in the XY plane at the current Z depth.

**Syntax:**
```csharp
public void Triangle(
	Point2D point1,
	Point2D point2,
	Point2D point3,
	bool filled
)
```

---

### Triangle
Renders a 3D triangle.

**Syntax:**
```csharp
public void Triangle(
	Point3D point1,
	Point3D point2,
	Point3D point3,
	bool filled
)
```

---

### Vertex
Specifies polygon vertex.

**Syntax:**
```csharp
public void Vertex(
	Point3D coordinate
)
```

---

### VertexColor
Specifies color of next polygon vertex.

**Syntax:**
```csharp
public void VertexColor(
	Color color,
	double alpha
)
```

---

### VertexNormal
Specifies normal of next polygon vertex.

**Syntax:**
```csharp
public void VertexNormal(
	Vector3D normal
)
```

---
