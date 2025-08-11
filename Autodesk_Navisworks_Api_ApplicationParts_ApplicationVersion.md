# ApplicationVersion Class
**Namespace:** Autodesk.Navisworks.Api.ApplicationParts

## Remarks
An instance of this class can be obtained usingAutodesk.Navisworks.Api.Application.Versionand provides information about the version of the currently running API and Runtime. Autodesk.Navisworks.Api.Application.Version

## Examples
```csharp
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Linq;
using System.Windows.Forms;

using System.Text;

using Autodesk.Navisworks.Api.Controls;

      public static void GetApplicationInfo()
      {
         StringBuilder output = new StringBuilder();
         output.AppendLine("Application information");
         output.AppendLine();
         output.Append("Api Version (Major): ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.ApiMajor.ToString());
         output.Append("Api Version (Minor): ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.ApiMinor.ToString());
         output.Append("Build Number: ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.Build.ToString());
         output.Append("Stable?: ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.IsApiStable.ToString());
         output.Append("Beta?: ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.IsRuntimeBeta.ToString());
         output.Append("Runtime: ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.Runtime);
         output.Append("Runtime Language: ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.RuntimeLanguage.ToString());
         output.Append("Runtime Version (Major): ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.RuntimeMajor.ToString());
         output.Append("Runtime Version (Minor): ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.RuntimeMinor.ToString());
      }
```

## Properties

### ApiMajor
Major version number for the Navisworks API.
Changes when a non-backwards compatible change is made to a stable version of the API.
Always less than or equal toRuntimeMajor.

**Syntax:**
```csharp
public int ApiMajor { get; }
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

      public static void GetApplicationInfo()
      {
         StringBuilder output = new StringBuilder();
         output.AppendLine("Application information");
         output.AppendLine();
         output.Append("Api Version (Major): ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.ApiMajor.ToString());
         output.Append("Api Version (Minor): ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.ApiMinor.ToString());
         output.Append("Build Number: ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.Build.ToString());
         output.Append("Stable?: ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.IsApiStable.ToString());
         output.Append("Beta?: ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.IsRuntimeBeta.ToString());
         output.Append("Runtime: ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.Runtime);
         output.Append("Runtime Language: ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.RuntimeLanguage.ToString());
         output.Append("Runtime Version (Major): ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.RuntimeMajor.ToString());
         output.Append("Runtime Version (Minor): ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.RuntimeMinor.ToString());
      }
```

---

### ApiMinor
Minor version number for the Navisworks API.
Changes when there is a behavioral or minor change to a stable version of the API
that may have an impact on backwards compatibility.
Always less than or equal toRuntimeMinor.

**Syntax:**
```csharp
public int ApiMinor { get; }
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

      public static void GetApplicationInfo()
      {
         StringBuilder output = new StringBuilder();
         output.AppendLine("Application information");
         output.AppendLine();
         output.Append("Api Version (Major): ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.ApiMajor.ToString());
         output.Append("Api Version (Minor): ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.ApiMinor.ToString());
         output.Append("Build Number: ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.Build.ToString());
         output.Append("Stable?: ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.IsApiStable.ToString());
         output.Append("Beta?: ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.IsRuntimeBeta.ToString());
         output.Append("Runtime: ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.Runtime);
         output.Append("Runtime Language: ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.RuntimeLanguage.ToString());
         output.Append("Runtime Version (Major): ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.RuntimeMajor.ToString());
         output.Append("Runtime Version (Minor): ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.RuntimeMinor.ToString());
      }
```

---

### Build
Build number for Api and Runtime. Changes on every build (and hence every release).

**Syntax:**
```csharp
public int Build { get; }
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

      public static void GetApplicationInfo()
      {
         StringBuilder output = new StringBuilder();
         output.AppendLine("Application information");
         output.AppendLine();
         output.Append("Api Version (Major): ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.ApiMajor.ToString());
         output.Append("Api Version (Minor): ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.ApiMinor.ToString());
         output.Append("Build Number: ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.Build.ToString());
         output.Append("Stable?: ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.IsApiStable.ToString());
         output.Append("Beta?: ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.IsRuntimeBeta.ToString());
         output.Append("Runtime: ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.Runtime);
         output.Append("Runtime Language: ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.RuntimeLanguage.ToString());
         output.Append("Runtime Version (Major): ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.RuntimeMajor.ToString());
         output.Append("Runtime Version (Minor): ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.RuntimeMinor.ToString());
      }
```

---

### IsApiStable
Is this version of the API stable ? If false, breaking changes may be made at any time and client
code must be recompiled for every build. Api will be unstable for alpha and early beta releases.

**Syntax:**
```csharp
public bool IsApiStable { get; }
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

      public static void GetApplicationInfo()
      {
         StringBuilder output = new StringBuilder();
         output.AppendLine("Application information");
         output.AppendLine();
         output.Append("Api Version (Major): ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.ApiMajor.ToString());
         output.Append("Api Version (Minor): ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.ApiMinor.ToString());
         output.Append("Build Number: ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.Build.ToString());
         output.Append("Stable?: ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.IsApiStable.ToString());
         output.Append("Beta?: ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.IsRuntimeBeta.ToString());
         output.Append("Runtime: ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.Runtime);
         output.Append("Runtime Language: ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.RuntimeLanguage.ToString());
         output.Append("Runtime Version (Major): ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.RuntimeMajor.ToString());
         output.Append("Runtime Version (Minor): ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.RuntimeMinor.ToString());
      }
```

---

### IsRuntimeBeta
Is this an alpha or beta version of the runtime ?

**Syntax:**
```csharp
public bool IsRuntimeBeta { get; }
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

      public static void GetApplicationInfo()
      {
         StringBuilder output = new StringBuilder();
         output.AppendLine("Application information");
         output.AppendLine();
         output.Append("Api Version (Major): ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.ApiMajor.ToString());
         output.Append("Api Version (Minor): ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.ApiMinor.ToString());
         output.Append("Build Number: ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.Build.ToString());
         output.Append("Stable?: ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.IsApiStable.ToString());
         output.Append("Beta?: ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.IsRuntimeBeta.ToString());
         output.Append("Runtime: ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.Runtime);
         output.Append("Runtime Language: ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.RuntimeLanguage.ToString());
         output.Append("Runtime Version (Major): ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.RuntimeMajor.ToString());
         output.Append("Runtime Version (Minor): ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.RuntimeMinor.ToString());
      }
```

---

### Runtime
Identifies the Navisworks runtime that is providing this implementation of the API. Will typically
be an installed Navisworks product.

**Syntax:**
```csharp
public string Runtime { get; }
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

      public static void GetApplicationInfo()
      {
         StringBuilder output = new StringBuilder();
         output.AppendLine("Application information");
         output.AppendLine();
         output.Append("Api Version (Major): ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.ApiMajor.ToString());
         output.Append("Api Version (Minor): ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.ApiMinor.ToString());
         output.Append("Build Number: ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.Build.ToString());
         output.Append("Stable?: ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.IsApiStable.ToString());
         output.Append("Beta?: ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.IsRuntimeBeta.ToString());
         output.Append("Runtime: ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.Runtime);
         output.Append("Runtime Language: ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.RuntimeLanguage.ToString());
         output.Append("Runtime Version (Major): ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.RuntimeMajor.ToString());
         output.Append("Runtime Version (Minor): ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.RuntimeMinor.ToString());
      }
```

---

### RuntimeLanguage
Gets the language code corresponding to the one Navisworks is using.

**Syntax:**
```csharp
public string RuntimeLanguage { get; }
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

      public static void GetApplicationInfo()
      {
         StringBuilder output = new StringBuilder();
         output.AppendLine("Application information");
         output.AppendLine();
         output.Append("Api Version (Major): ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.ApiMajor.ToString());
         output.Append("Api Version (Minor): ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.ApiMinor.ToString());
         output.Append("Build Number: ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.Build.ToString());
         output.Append("Stable?: ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.IsApiStable.ToString());
         output.Append("Beta?: ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.IsRuntimeBeta.ToString());
         output.Append("Runtime: ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.Runtime);
         output.Append("Runtime Language: ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.RuntimeLanguage.ToString());
         output.Append("Runtime Version (Major): ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.RuntimeMajor.ToString());
         output.Append("Runtime Version (Minor): ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.RuntimeMinor.ToString());
      }
```

---

### RuntimeMajor
Major version number for the current Navisworks Runtime.
This changes with every major (annual) release of Navisworks products.

**Syntax:**
```csharp
public int RuntimeMajor { get; }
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

      public static void GetApplicationInfo()
      {
         StringBuilder output = new StringBuilder();
         output.AppendLine("Application information");
         output.AppendLine();
         output.Append("Api Version (Major): ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.ApiMajor.ToString());
         output.Append("Api Version (Minor): ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.ApiMinor.ToString());
         output.Append("Build Number: ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.Build.ToString());
         output.Append("Stable?: ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.IsApiStable.ToString());
         output.Append("Beta?: ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.IsRuntimeBeta.ToString());
         output.Append("Runtime: ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.Runtime);
         output.Append("Runtime Language: ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.RuntimeLanguage.ToString());
         output.Append("Runtime Version (Major): ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.RuntimeMajor.ToString());
         output.Append("Runtime Version (Minor): ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.RuntimeMinor.ToString());
      }
```

---

### RuntimeMinor
Minor version number for the current Navisworks Runtime.
This changes with every minor (service pack or subscription release) update of Navisworks products.

**Syntax:**
```csharp
public int RuntimeMinor { get; }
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

      public static void GetApplicationInfo()
      {
         StringBuilder output = new StringBuilder();
         output.AppendLine("Application information");
         output.AppendLine();
         output.Append("Api Version (Major): ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.ApiMajor.ToString());
         output.Append("Api Version (Minor): ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.ApiMinor.ToString());
         output.Append("Build Number: ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.Build.ToString());
         output.Append("Stable?: ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.IsApiStable.ToString());
         output.Append("Beta?: ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.IsRuntimeBeta.ToString());
         output.Append("Runtime: ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.Runtime);
         output.Append("Runtime Language: ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.RuntimeLanguage.ToString());
         output.Append("Runtime Version (Major): ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.RuntimeMajor.ToString());
         output.Append("Runtime Version (Minor): ");
         output.AppendLine(Autodesk.Navisworks.Api.Application.Version.RuntimeMinor.ToString());
      }
```

---

### RuntimeProductName
The complete product name for the Navisworks runtime that is providing
this implementation of the API.

**Syntax:**
```csharp
public string RuntimeProductName { get; }
```

---

## Methods

### Equals
Determines whether the specifiedObjectis equal to the currentObject.

---

### Finalize
Allows anObjectto attempt to free resources and perform other cleanup operations before theObjectis reclaimed by garbage collection.

---

### GetHashCode
Serves as a hash function for a particular type.GetHashCode()()()()is suitable for use in hashing algorithms and data structures like a hash table.

---

### GetType
Gets theTypeof the current instance.

---

### MemberwiseClone
Creates a shallow copy of the currentObject.

---

### ToString
Returns aStringthat represents the currentObject.

---
