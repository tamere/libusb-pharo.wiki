The documentation on this page follow the same structure as the [corresponding libusb documentaiton page](http://libusb.sourceforge.net/api-1.0/group__dev.html).

## Typedefs
| libusb typedef                                           | Pharo object              |
|:---------------------------------------------------------|:--------------------------|
| typedef struct libusb_device libusb_device               | LUDevice                  |
| typedef struct libusb_device_handle libusb_device_handle | **Not implemented (yet)** |

## Enumerations
Each enumeration value can be accessed by calling a method having the name of the value on the
corresponding class.

For example: `LUSpeedEnumeration LIBUSB_SPEED_FULL`.

| libusb enumeration                              | Pharo object                      |
|:------------------------------------------------|:----------------------------------|
| enum libusb_speed                               | LUSpeedEnumeration                |
| enum libusb_supported_speed                     | LUSupportedSpeedEnumeration       |
| enum libusb_usb_2_0_extension_attributes        | LUUsb20ExtensionAttributes        |
| enum libusb_ss_usb_device_capability_attributes | LUSSUsbDeviceCapabilityAttributes |
| enum libusb_bos_type                            | LUBosType                         |

## Functions
| libusb function                                        | LULibusb's message            |
|:-------------------------------------------------------|:------------------------------|