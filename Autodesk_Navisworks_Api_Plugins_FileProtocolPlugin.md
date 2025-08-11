# FileProtocolPlugin Class
**Namespace:** Autodesk.Navisworks.Api.Plugins



## Constructors

### FileProtocolPlugin
Default constructor.

**Syntax:**
```csharp
protected FileProtocolPlugin()
```

---

## Properties

### DeveloperId
The 4 character ADN developer code or a GUID. The combination of this andNameshould make the plugin unique

**Syntax:**
```csharp
public string DeveloperId { get; }
```

---

### Id
The full identifier for the plugin. This is formed asName.DeveloperId

**Syntax:**
```csharp
public string Id { get; }
```

---

### IsRemote
Does this protocol access remote data?

**Syntax:**
```csharp
public abstract bool IsRemote { get; }
```

---

### Name
The name of the Plugin. The combination of this andDeveloperIdshould make the plugin unique

**Syntax:**
```csharp
public string Name { get; }
```

---

### PluginRecord
The PluginRecord that provides access to the attribute defined properties for this plugin.

**Syntax:**
```csharp
public PluginRecord PluginRecord { get; }
```

---

### SupportedSchemes
List of schemes that this protocol supports.

**Syntax:**
```csharp
public abstract IEnumerable<string> SupportedSchemes { get; }
```

---

### SupportsDirectOpen
Does this protocol support direct opening of a file?

**Syntax:**
```csharp
public abstract bool SupportsDirectOpen { get; }
```

---

### SupportsGetPut
Does this protocol support the GetFile and PutFile methods?

**Syntax:**
```csharp
public abstract bool SupportsGetPut { get; }
```

---

### SupportsOwnCache
Does this protocol support it's own cache?

**Syntax:**
```csharp
public abstract bool SupportsOwnCache { get; }
```

---

## Methods

### Equals
Determines whether the specifiedObjectis equal to the currentObject.

---

### Finalize
Allows anObjectto attempt to free resources and perform other cleanup operations before theObjectis reclaimed by garbage collection.

---

### GetFile
Downloads a remote URI to a local path.

**Syntax:**
```csharp
public abstract bool GetFile(
	Uri uri,
	string localPath,
	Progress progress
)
```

---

### GetFileInfo
Returns information about a URI.

**Syntax:**
```csharp
public abstract bool GetFileInfo(
	Uri uri,
	FileMetadata info
)
```

---

### GetFileToCache
Downloads a remote URI to the protocols internal cache.

**Syntax:**
```csharp
public abstract bool GetFileToCache(
	Uri uri,
	Progress progress,
	out string cachePath
)
```

---

### GetHashCode
Serves as a hash function for a particular type.GetHashCode()()()()is suitable for use in hashing algorithms and data structures like a hash table.

---

### GetString
Looks up a localizable string that is specific to this plugin

**Syntax:**
```csharp
public string GetString(
	string name
)
```

---

### GetStringSafe
Looks up a localizable string that is specific to this plugin

**Syntax:**
```csharp
public string GetStringSafe(
	string name
)
```

---

### GetType
Gets theTypeof the current instance.

---

### IsSelfEnabled
Called once to determines if the plugin is enabled.
Only called if PluginRecord.SupportsIsSelfEnabled is true

**Syntax:**
```csharp
protected virtual bool IsSelfEnabled()
```

---

### MemberwiseClone
Creates a shallow copy of the currentObject.

---

### OnLoaded
Called once immediately after the plugin has been loaded (created).
Plugins are loaded on demand so this may be some time after application startup.
Default implementation does nothing.
This is a good place to subscribe to API events.

**Syntax:**
```csharp
protected virtual void OnLoaded()
```

---

### OnUnloading
Called once just before the plugin is unloaded. If the plugin implementsIDisposable, then
Dispose will be called immediately after the plugin is unloaded.
Plugins are typically unloaded at application shutdown or when the end user has disabled a plugin.
Default implementation does nothing.
This is a good place to unsubscribe from API events.

**Syntax:**
```csharp
protected virtual void OnUnloading()
```

---

### OpenFile
Directly opens a URI.

**Syntax:**
```csharp
public abstract FileProtocolHandle OpenFile(
	Uri uri,
	FileProtocolOpenMode mode
)
```

---

### PutFile
Uploads a file to a remote URI.

**Syntax:**
```csharp
public abstract bool PutFile(
	string localPath,
	Uri uri,
	Progress progress
)
```

---

### ToString
Returns aStringthat represents the currentObject.

---

### TryGetDisplayName
Returns the normal display name for a given URI.

**Syntax:**
```csharp
public abstract bool TryGetDisplayName(
	Uri uri,
	out string displayName
)
```

---

### TryGetMRUPath
Returns the path to store in the MRU list for a given URI.

**Syntax:**
```csharp
public abstract bool TryGetMRUPath(
	Uri logicalUri,
	out string mruPath
)
```

---

### TryGetPhysicalPath
Returns the verbose display name for a given URI.

**Syntax:**
```csharp
public abstract bool TryGetPhysicalPath(
	Uri logicalUri,
	out string physicalPath
)
```

---

### TryGetString
Looks up a localizable string that is specific to this plugin

**Syntax:**
```csharp
public string TryGetString(
	string name
)
```

---

### TryGetVerboseDisplayName
Returns the verbose display name for a given URI.

**Syntax:**
```csharp
public abstract bool TryGetVerboseDisplayName(
	Uri uri,
	out string displayName
)
```

---

### TryResolveAbsolute
Called to resolve an absolute URI.

**Syntax:**
```csharp
public abstract bool TryResolveAbsolute(
	string originalParent,
	string originalChild,
	string resolvedParent,
	out string resolvedChild
)
```

---

### TryResolveRelative
Called to resolve an relative URI.

**Syntax:**
```csharp
public abstract bool TryResolveRelative(
	string resolvedParent,
	string relativeChild,
	out string resolvedChild
)
```

---
