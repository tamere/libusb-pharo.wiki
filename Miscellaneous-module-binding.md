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
| libusb function                                          | LULibusb's message       |
|:---------------------------------------------------------|:-------------------------|
| int libusb_has_capability (uint32_t capability)          | #libusbHasCapability:    |
| const char * libusb_error_name (int error_code)          | #libusbErrorNameForCode: |
| const struct libusb_version * libusb_get_version (void)  | #libusbGetVersion        |
| static uint16_t libusb_cpu_to_le16 (const uint16_t x)    | **Not implemented**      |
| int libusb_setlocale (const char *locale)                | #libusbSetLocal:         |
| const char * libusb_strerror (enum libusb_error errcode) | #libusbStrerrorForCode:  |