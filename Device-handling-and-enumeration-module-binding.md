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
| libusb function                                                              | LULibusb's message            |
|:-----------------------------------------------------------------------------|:------------------------------|
| ssize_t libusb_get_device_list (libusb_context *ctx, libusb_device ***list)  | #libusbGetDeviceListContext:devices: |
| void libusb_free_device_list (libusb_device **list, int unref_devices)       | #libusbFreeDeviceList:unrefDevices: |
| uint8_t libusb_get_bus_number (libusb_device *dev)                           | #libusbGetBusNumber: |
| uint8_t libusb_get_port_number (libusb_device *dev)                          | #libusbGetPortNumber: |
| int libusb_get_port_numbers (libusb_device *dev, uint8_t *port_numbers, int port_numbers_len) | #libusbGetPortNumbersForDevice:portNumbersArray:length: |
| int libusb_get_port_path (libusb_context *ctx, libusb_device *dev, uint8_t *port_numbers, uint8_t port_numbers_len) | **Not implemented (deprecated)** |
| libusb_device * libusb_get_parent (libusb_device *dev) | #libusbGetParent: |
| uint8_t libusb_get_device_address (libusb_device *dev) | #libusbGetDeviceAddress: |
| int libusb_get_device_speed (libusb_device *dev) | #libusbGetDeviceSpeed:  |
| int libusb_get_max_packet_size (libusb_device *dev, unsigned char endpoint) | **Not implemented (yet)** |
| int libusb_get_max_iso_packet_size (libusb_device *dev, unsigned char endpoint) | **Not implemented (yet)** |
| libusb_device * libusb_ref_device (libusb_device *dev) | **Not implemented (yet)** |
| void libusb_unref_device (libusb_device *dev) | **Not implemented (yet)** |
| int libusb_open (libusb_device *dev, libusb_device_handle **handle) | **Not implemented (yet)** |
| libusb_device_handle * libusb_open_device_with_vid_pid (libusb_context *ctx, uint16_t vendor_id, uint16_t product_id) | **Not implemented (yet)** |
| void 	libusb_close (libusb_device_handle *dev_handle) | **Not implemented (yet)** |
| libusb_device * libusb_get_device (libusb_device_handle *dev_handle) | **Not implemented (yet)** |
| int libusb_get_configuration (libusb_device_handle *dev, int *config) | **Not implemented (yet)** |
| int libusb_set_configuration (libusb_device_handle *dev, int configuration) | **Not implemented (yet)** |
| int libusb_claim_interface (libusb_device_handle *dev, int interface_number) | **Not implemented (yet)** |
| int libusb_release_interface (libusb_device_handle *dev, int interface_number) | **Not implemented (yet)** |
| int libusb_set_interface_alt_setting (libusb_device_handle *dev, int interface_number, int alternate_setting) | **Not implemented (yet)** |
| int libusb_clear_halt (libusb_device_handle *dev, unsigned char endpoint) | **Not implemented (yet)** |
| int libusb_reset_device (libusb_device_handle *dev) | **Not implemented (yet)** |
| int libusb_kernel_driver_active (libusb_device_handle *dev, int interface_number) | **Not implemented (yet)** |
| int libusb_detach_kernel_driver (libusb_device_handle *dev, int interface_number) | **Not implemented (yet)** |
| int libusb_attach_kernel_driver (libusb_device_handle *dev, int interface_number) | **Not implemented (yet)** |
| int libusb_set_auto_detach_kernel_driver (libusb_device_handle *dev, int enable) | **Not implemented (yet)** |