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
| libusb function  | LULibusb's message            |
|:-----------------|:------------------------------|
| libusb_get_device_list | #libusbGetDeviceListContext:devices: |
| libusb_free_device_list | #libusbFreeDeviceList:unrefDevices: |
| libusb_get_bus_number | #libusbGetBusNumber: |
| libusb_get_port_number | #libusbGetPortNumber: |
| libusb_get_port_numbers | #libusbGetPortNumbersForDevice:portNumbersArray:length: |
| libusb_get_port_path | **Not implemented (deprecated)** |
| libusb_get_parent | #libusbGetParent: |
| libusb_get_device_address | #libusbGetDeviceAddress: |
| libusb_get_device_speed | #libusbGetDeviceSpeed:  |
| libusb_get_max_packet_size | #libusbGetMaxPacketSizeFor:endpoint: |
| libusb_get_max_iso_packet_size | #libusbGetMaxIsoPacketSizeFor:endpoint: |
| libusb_ref_device | #libusbRefDevice: |
| libusb_unref_device | #libusbUnrefDevice: |
| libusb_open | #libusbOpen:handle: |
| libusb_open_device_with_vid_pid | #libubOpenDeviceForContext:withVid:pid: |
| libusb_close | #libusbClose: |
| libusb_get_device | #libusbGetDevice: |
| libusb_get_configuration | #libusbGetConfiguration:for: |
| libusb_set_configuration | #libusbSetConfiguration:for: |
| libusb_claim_interface | #libusbClaimInterfaceNumber:for: |
| libusb_release_interface | #libusbReleaseInterfaceNumber:for: |
| libusb_set_interface_alt_setting | #libusbSetInterfaceAltSettingFor:interfaceNumber:altSetting: |
| libusb_clear_halt | #libusbClearHaltFor:endpoint: |
| libusb_reset_device | #libusbResetDevice: |
| libusb_kernel_driver_active | #libusbKernelDriverActiveFor:atInterfaceNumber: |
| libusb_detach_kernel_driver | #libusbDetachKernelDriverFor:atInterfaceNumber: |
| libusb_attach_kernel_driver | #libusbAttachKernelDriverFor:atInterfaceNumber: |
| libusb_set_auto_detach_kernel_driver | #libusbSetAutoDetachKernelDriverFor:to: |