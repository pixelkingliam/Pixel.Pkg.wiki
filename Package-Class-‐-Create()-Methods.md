# Package Class - Create Methods

## `Create(byte[] data)` Method

Creates a new `Package` instance with data from an uncompressed byte array.

### Parameters

- `data` (Type: `byte[]`) - The uncompressed byte array representing the package data.

### Returns

A new `Package` instance containing the compressed package data.

### Example

```csharp
byte[] myData = File.ReadAllBytes("data.bin");
Package myPackage = Package.Create(myData);
```
---

## `Create(Stream data)` Method

Creates a new `Package` instance with data from an uncompressed stream.

### Parameters

- `data` (Type: `Stream`) - The uncompressed stream representing the package data.

### Returns

A new `Package` instance containing the compressed package data.

### Example

```csharp
Stream myDataStream = File.OpenRead("data.bin");
Package myPackage = Package.Create(myDataStream);
```