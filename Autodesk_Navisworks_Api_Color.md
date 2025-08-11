# Color Class
**Namespace:** Autodesk.Navisworks.Api

## Remarks
Represents a color, used in the Navisworks environment. The properties for red, green and blue components are all double values in the range between 0.0 and 1.0


## Constructors

### Color
Create a color from float (r,g,b) components in the range 0 to 1

**Syntax:**
```csharp
public Color(
	double red,
	double green,
	double blue
)
```

**Examples:**
```csharp
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Linq;
using System.Windows.Forms;

using System.Text;

using Autodesk.Navisworks.Api.Controls;

      static public void CreatColor()
      {
         Autodesk.Navisworks.Api.Color red = new Color(1.0, 0.0, 0.0);

         Autodesk.Navisworks.Api.Color green = new Color(0.0, 1.0, 0.0);

         Autodesk.Navisworks.Api.Color blue = new Color(0.0, 0.0, 1.0);

         Autodesk.Navisworks.Api.Color purple = red.Add(blue);

         Autodesk.Navisworks.Api.Color white = purple.Add(green);

         Autodesk.Navisworks.Api.Color black = white.Subtract(white);
      }
```

---

## Properties

### B
Blue color component (in range 0 to 1)

**Syntax:**
```csharp
public double B { get; }
```

---

### Black
Returns a Color initialized to black

**Syntax:**
```csharp
public static Color Black { get; }
```

---

### Blue
Returns a Color initialized to blue

**Syntax:**
```csharp
public static Color Blue { get; }
```

---

### G
Green color component (in range 0 to 1)

**Syntax:**
```csharp
public double G { get; }
```

---

### Green
Returns a Color initialized to green

**Syntax:**
```csharp
public static Color Green { get; }
```

---

### IsBlack
Is color black ?

**Syntax:**
```csharp
public bool IsBlack { get; }
```

---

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

### Item
**Syntax:**
```csharp
public double this[
	int index
] { get; }
```

---

### R
Red color component (in range 0 to 1)

**Syntax:**
```csharp
public double R { get; }
```

---

### Red
Returns a Color initialized to red

**Syntax:**
```csharp
public static Color Red { get; }
```

---

### White
Returns a Color initialized to white

**Syntax:**
```csharp
public static Color White { get; }
```

---

## Methods

### Add
Adds two colors to create another color. Same as operator+

**Syntax:**
```csharp
public Color Add(
	Color color
)
```

**Examples:**
```csharp
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Linq;
using System.Windows.Forms;

using System.Text;

using Autodesk.Navisworks.Api.Controls;

      static public void CreatColor()
      {
         Autodesk.Navisworks.Api.Color red = new Color(1.0, 0.0, 0.0);

         Autodesk.Navisworks.Api.Color green = new Color(0.0, 1.0, 0.0);

         Autodesk.Navisworks.Api.Color blue = new Color(0.0, 0.0, 1.0);

         Autodesk.Navisworks.Api.Color purple = red.Add(blue);

         Autodesk.Navisworks.Api.Color white = purple.Add(green);

         Autodesk.Navisworks.Api.Color black = white.Subtract(white);
      }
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

### Equals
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

### FromByteRGB
Create a color from byte (r,g,b) components in the range 0 to 255

**Syntax:**
```csharp
public static Color FromByteRGB(
	byte red,
	byte green,
	byte blue
)
```

---

### GetClampedByteValue
Return color components as clamped bytes (in range 0 to 255)

**Syntax:**
```csharp
public byte GetClampedByteValue(
	int index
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

### MemberwiseClone
Creates a shallow copy of the currentObject.

---

### Multiply
Scales intensity of color by value. Same as operator*

**Syntax:**
```csharp
public Color Multiply(
	double value
)
```

---

### Subtract
Subtracts color to create another color. Same as operator-

**Syntax:**
```csharp
public Color Subtract(
	Color color
)
```

**Examples:**
```csharp
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Linq;
using System.Windows.Forms;

using System.Text;

using Autodesk.Navisworks.Api.Controls;

      static public void CreatColor()
      {
         Autodesk.Navisworks.Api.Color red = new Color(1.0, 0.0, 0.0);

         Autodesk.Navisworks.Api.Color green = new Color(0.0, 1.0, 0.0);

         Autodesk.Navisworks.Api.Color blue = new Color(0.0, 0.0, 1.0);

         Autodesk.Navisworks.Api.Color purple = red.Add(blue);

         Autodesk.Navisworks.Api.Color white = purple.Add(green);

         Autodesk.Navisworks.Api.Color black = white.Subtract(white);
      }
```

---

### ToString
**Syntax:**
```csharp
public override string ToString()
```

---

### ToVector3D
Convert color to a Vector3D

**Syntax:**
```csharp
public Vector3D ToVector3D()
```

---

## Operators

### Addition
Adds the R, G and B values of value1 and value2 and returns the resulting Color

**Syntax:**
```csharp
public static Color operator +(
	Color value1,
	Color value2
)
```

---

### Multiply
Multiplies the R, G and B values of color by intensity and returns the Resulting Color

**Syntax:**
```csharp
public static Color operator *(
	double intensity,
	Color color
)
```

---

### Multiply
Multiplies the R, G and B values of color by intensity and returns the Resulting Color

**Syntax:**
```csharp
public static Color operator *(
	Color color,
	double intensity
)
```

---

### Subtraction
Subtracts the R, G and B values of value2 from value1 and returns the resulting Color

**Syntax:**
```csharp
public static Color operator -(
	Color value1,
	Color value2
)
```

---
