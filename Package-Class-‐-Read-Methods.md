# Package Class - Read Methods

## `Read(Stream stream)` Method

Reads a package file represented as a `Stream` and returns a `Package` instance.

### Parameters

- `stream` (Type: `Stream`) - The stream of the package file.

### Returns

A `Package` instance representing the package read from the provided stream.

### Example

```csharp
using System.IO;
Package myPackage = Package.Read(File.OpenRead("myPackage.pkg"));
```

### Remarks

The `Read(Stream stream)` method is used to read a package from a stream, making it convenient for handling packages stored in memory or transmitted over a network.

---

## `Read(byte[] bytes)` Method

Reads a package file represented as a byte array and returns a `Package` instance.

### Parameters

- `bytes` (Type: `byte[]`) - The byte array representing the package file.

### Returns

A `Package` instance representing the package read from the provided byte array.

### Example

```csharp
byte[] packageData = File.ReadAllBytes("myPackage.pkg");
Package myPackage = Package.Read(packageData);
```

### Remarks

The `Read(byte[] bytes)` method is useful for reading packages stored as byte arrays, often obtained from files or received from network communication.

---

## `Read(string path)` Method

Reads a package file from a specified path and returns a `Package` instance.

### Parameters

- `path` (Type: `string`) - The path of the package file to be read.

### Returns

A `Package` instance representing the package read from the specified file.

### Example

```csharp
Package myPackage = Package.Read("C:\\Packages\\myPackage.pkg");
```

### Remarks

The `Read(string path)` method simplifies the process of reading a package from a file on disk. It opens the file, reads its contents, and constructs a `Package` instance for further use.

---

These `Read` methods provide convenient ways to load package data from different sources, such as streams, byte arrays, or file paths, into a `Package` instance for further processing or manipulation. Depending on your scenario, you can choose the most suitable method for reading packages into your application.