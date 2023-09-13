# Package Class - ToStream() Method

## `ToStream()` Method

Creates a stream representation of the compressed package, ready for writing. This method allows you to obtain the package data in a stream format suitable for writing to a file or transmitting over a network.

### Returns

A `Stream` object representing the compressed package.

### Example

```csharp
Package myPackage = Package.Read("myPackage.pkg");
Stream packageStream = myPackage.ToStream();

// Now you can save the package stream to a file or send it over a network.
```

### Remarks

The `ToStream()` method combines the metadata and compressed data of the package into a single stream. It first serializes the package's metadata to JSON format and encodes it as UTF-8. Then, it writes the package's magic bytes, metadata length, serialized metadata, and compressed data into the output stream.

This method is useful when you want to store the package data as a file or send it over a network, as it provides an efficient way to obtain the package data in a format that can be easily handled and transmitted.