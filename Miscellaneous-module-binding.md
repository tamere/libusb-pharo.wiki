The documentation on this page follow the same structure as the [corresponding libusb documentation page](http://libusb.sourceforge.net/api-1.0/group__misc.html).

## Enumerations
Each enumeration value can be accessed by calling a method having the name of the value on the corresponding class.

For example: `LUErrorEnumeration LIBUSB_SUCCESS`.

| libusb enumeration            | Pharo object                  |
|:------------------------------|:------------------------------|
| enum libusb_standard_request  | LUStandardRequestEnumeration  |
| enum libusb_request_type      | LURequestTypeEnumeration      |
| enum libusb_request_recipient | LURequestRecipientEnumeration |
| enum libusb_error             | LUErrorEnumeration            |
| enum libusb_capability        | LUCapabilityEnumeration       |

## Functions
| libusb function | LULibusb's message       |
|:----------------|:-------------------------|
| libusb_has_capability | #libusbHasCapability:    |
| libusb_error_name | #libusbErrorNameForCode: |
| libusb_get_version | #libusbGetVersion        |
| libusb_cpu_to_le16 | **Not implemented**      |
| libusb_setlocale | #libusbSetLocal:         |
| libusb_strerror | #libusbStrerrorForCode:  |