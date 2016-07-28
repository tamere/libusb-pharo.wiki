The `HIDLibusbBackend` from `HumanInterfaceDevice-Libusb` package provides a backend that uses `LibUsb` package.
This package can be used as a canva to see how to implement a new backend.

## Methods to override
- `#defaultRequestsTimout`: To set the default timeout of USB requests.
- `#hidInterfaces`: To return the hid interfaces numbers.
- `#fetchReportDescriptor`: To fetch a new report descriptor from the device. The report descriptor returned is a byte array.
- `#getIdleForId:`: To get the idle time of the device (see hid spec for more details).
- `#getProtocol`: To get the protocol number (0 or 1).
- `#getReportFromControlPipeWithType:id:`: To get a report from the control pipe. The report returned is a byte array.
- `#getReportFromInterruptInPipeWithType:id:`: To get a report from the interrupt-in pipe. The report returned is a byte array.
- `#getReportFromInterruptOutPipeWithType:id:`: To get a report from the interrupt-out pipe. The report returned is a byte array.
- `#setBootProtocol`: The the protocol to be "boot" (see hid spec for more details).
- `#setIdle:forId:`: Set the idle time for the report id given as parameter (see hid spec for more details).
- `#setReport:withType:id:`: Set the report with the id/type given as parameter. The report given as parameter must be a byte array.
- `#setReportProtocol`: The the protocol to be "report" (see hid spec for more details).
- `#open`: Defines actions to do before taking the control of the device.
- `#close`: Defines actions to do after releasing the control device.
- `#releaseDeviceControl`: Actions to release the control of the device.
- `#takeDeviceControl`: Actions to take the control of the device.