# Package Class - GetCompressedData() Method

## `GetCompressedData()` Method

Gets a MemoryStream containing the compressed data of the `Package`.

### Returns

A `MemoryStream` object containing the compressed data (compressed using Deflate) of the `Package`.

### Example

```csharp
Package myPackage = Package.Read("myPackage.pkg");
MemoryStream compressedData = myPackage.GetCompressedData();

// You can use this compressed data stream if you have specific use cases that require access to the compressed data.
```

### Remarks

The `GetCompressedData()` method provides direct access to the compressed data stored within the package. While it is available for use, you typically shouldn't need to access the compressed data directly in most scenarios.