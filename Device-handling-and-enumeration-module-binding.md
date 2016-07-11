The documentation on this page follow the same structure as the [corresponding libusb documentation page](http://libusb.sourceforge.net/api-1.0/group__dev.html).

## Typedefs
| libusb typedef                                           | Pharo object   |
|:---------------------------------------------------------|:---------------|
| typedef struct libusb_device libusb_device               | LUDevice       |
| typedef struct libusb_device_handle libusb_device_handle | LUDeviceHandle |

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
| int libusb_get_max_packet_size (libusb_device *dev, unsigned char endpoint) | #libusbGetMaxPacketSizeFor:endpoint: |
| int libusb_get_max_iso_packet_size (libusb_device *dev, unsigned char endpoint) | #libusbGetMaxIsoPacketSizeFor:endpoint: |
| libusb_device * libusb_ref_device (libusb_device *dev) | #libusbRefDevice: |
| void libusb_unref_device (libusb_device *dev) | #libusbUnrefDevice: |
| int libusb_open (libusb_device *dev, libusb_device_handle **handle) | #libusbOpen:handle: |
| libusb_device_handle * libusb_open_device_with_vid_pid (libusb_context *ctx, uint16_t vendor_id, uint16_t product_id) | #libubOpenDeviceForContext:withVid:pid: |
| void 	libusb_close (libusb_device_handle *dev_handle) | #libusbClose: |
| libusb_device * libusb_get_device (libusb_device_handle *dev_handle) | #libusbGetDevice: |
| int libusb_get_configuration (libusb_device_handle *dev, int *config) | #libusbGetConfiguration:for: |
| int libusb_set_configuration (libusb_device_handle *dev, int configuration) | #libusbSetConfiguration:for: |
| int libusb_claim_interface (libusb_device_handle *dev, int interface_number) | #libusbClaimInterfaceNumber:for: |
| int libusb_release_interface (libusb_device_handle *dev, int interface_number) | #libusbReleaseInterfaceNumber:for: |
| int libusb_set_interface_alt_setting (libusb_device_handle *dev, int interface_number, int alternate_setting) | #libusbSetInterfaceAltSettingFor:interfaceNumber:altSetting: |
| int libusb_clear_halt (libusb_device_handle *dev, unsigned char endpoint) | #libusbClearHaltFor:endpoint: |
| int libusb_reset_device (libusb_device_handle *dev) | #libusbResetDevice: |
| int libusb_kernel_driver_active (libusb_device_handle *dev, int interface_number) | #libusbKernelDriverActiveFor:atInterfaceNumber: |
| int libusb_detach_kernel_driver (libusb_device_handle *dev, int interface_number) | #libusbDetachKernelDriverFor:atInterfaceNumber: |
| int libusb_attach_kernel_driver (libusb_device_handle *dev, int interface_number) | #libusbAttachKernelDriverFor:atInterfaceNumber: |
| int libusb_set_auto_detach_kernel_driver (libusb_device_handle *dev, int enable) | #libusbSetAutoDetachKernelDriverFor:to: |