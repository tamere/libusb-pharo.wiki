Once you [got](https://github.com/tamerescrl/libusb-pharo/wiki/How-to-use-an-HIDBackend) and [parsed](https://github.com/tamerescrl/libusb-pharo/wiki/Parse-an-HID-report-descriptor-from-a-byte-array) an hid report descriptor or you [created one](https://github.com/tamerescrl/libusb-pharo/wiki/Generating-HID-report-descriptor), you may want to store it for later retreiving without having to connect the device. There is an API for that!

## Exporting as a String
```
reportDescriptor hexString
```

## Exporting as a ByteArray
```
reportDescriptor asByteArray
```

## Exporting in a text file
```
reportDescriptor writeHexTextInFile: FileReference workingDirectory / 'report_desc.hex.txt'
```