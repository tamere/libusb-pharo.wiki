The `HIDBackend` object provides generic methods to use a specific backend by [subclassing it](https://github.com/tamerescrl/libusb-pharo/wiki/How-to-create-a-new-HIDBackend). In the following examples, we are using the `HIDSimulatedBackend` but the explanations are valid for any backend used.

## Communicate with an hid device
**Ensure that you have write access on the device before executing the following code.**
```
backend := HIDSimulatedBackend vid: deviceVid pid: devicePid.

backend
    open;
    takeDeviceControl.

"This returns a byte array to be parsed."
reportDescriptor := backend reportDescriptor.

"This returns a byte array containing the report."
reportDescriptor
    getReportFromControlPipeWithType: HIDBackend GET_REPORT withId: 0.

backend
    releaseDeviceControl;
    close
```

Now that you know how to fetch reports from the device, it's time to learn [how to interpret them](https://github.com/tamerescrl/libusb-pharo/wiki/Get-and-parse-HID-reports)!