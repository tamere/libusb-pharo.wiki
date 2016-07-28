Usually, a device have its report descriptor so [using the backend](https://github.com/tamerescrl/libusb-pharo/wiki/How-to-use-an-HIDBackend), it is possible to get a byte array that represent the report descriptor encoded.

## HIDReportDescriptor from ByteArray
To convert this byte array into an HIDReportDescriptor, the procedure is simply:
```
HIDReportDescriptor fromByteArray: aByteArray.
```

## Other instance-creation methods of HIDReportDescriptor
As you can observe in class side of `HIDReportDescriptor`, the class can create instances from different objects:
- `Stream` of bytes,
- `ByteArray`
- `FileReference` of a binary file.
- `Stream` of hexadecimal `Character`s,
- Hexadecimal `String`
- `FileReference` of a text file holding an hexadecimal `String`

## Remarks:
- There are different possibilities to export an HIDReportDescriptor for later retrieving without having to connect the device detailed [here](https://github.com/tamerescrl/libusb-pharo/wiki/Exporting-an-HIDReportDescriptor).