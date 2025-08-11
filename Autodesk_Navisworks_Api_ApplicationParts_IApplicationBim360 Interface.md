# IApplicationBim360 Interface Class
**Namespace:** Autodesk.Navisworks.Api.ApplicationParts



## Properties

### Accounts
Gives access to all current Accounts.
Youu'll only get these once SignedIn.

**Syntax:**
```csharp
Collection<AccountInfo> Accounts { get; }
```

---

### HasAnyBim360ModelOpen
Returns true if any BIM 360 Models are loaded.

**Syntax:**
```csharp
bool HasAnyBim360ModelOpen { get; }
```

---

### IsSignedIn
BIM 360 SignIn support.

**Syntax:**
```csharp
bool IsSignedIn { get; }
```

---

## Methods

### GetRestApi
Rest Api access.

**Syntax:**
```csharp
Object GetRestApi(
	AccountInfo accountInfo
)
```

---

### GetRestApiV3
Rest Api access.

**Syntax:**
```csharp
Object GetRestApiV3(
	AccountInfo accountInfo
)
```

---

### ParseBim360Uri
Attempts to parse a string as a BIM 360 URI, and then determines resource information.

**Syntax:**
```csharp
ResourceInfo ParseBim360Uri(
	string input
)
```

---

### TryParseBim360Uri
Attempts to parse a string as a BIM 360 URI, and then determines resource information.

**Syntax:**
```csharp
bool TryParseBim360Uri(
	string input,
	out ResourceInfo uriInfo
)
```

---

## Events

### RefreshBeginning
Occurs when BIM 360 data is about to refresh.

**Syntax:**
```csharp
event EventHandler RefreshBeginning
```

---

### RefreshComplete
Occurs when the refresh of BIM 360 data is complete.

**Syntax:**
```csharp
event EventHandler RefreshComplete
```

---
