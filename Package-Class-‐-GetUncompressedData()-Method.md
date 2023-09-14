# Package Class - GetUncompressedData() Method

## `GetUncompressedData()` Method

Uncompresses the data stored within the package and returns it as a `MemoryStream`. This method is useful when you need access to the original uncompressed data contained in the package.

### Returns

A `MemoryStream` containing the uncompressed data from the package.

### Example

```csharp
Package myPackage = Package.Read("myPackage.pkg"); // read package file
byte[] uncompressedData = myPackage.GetUncompressedData().ToArray(); // uncompresses it and convert it to a byte array
File.WriteAllBytes("data", uncompressedData);
```

### Remarks

The `GetUncompressedData()` method reads the compressed data stored in the package and decompresses it. It then returns the uncompressed data as a `MemoryStream`, making it accessible for further processing or manipulation.