The documentation on this page follow the same structure as the [corresponding libusb documentation page](http://libusb.sourceforge.net/api-1.0/group__desc.html).

## Datastructures
| libusb datastructures                      | Pharo object                    |
|:-------------------------------------------|:--------------------------------|
| libusb_device_descriptor                   | LUDeviceDescriptor              |
| libusb_endpoint_descriptor                 | LUEndpointDescriptor            |
| libusb_interface_descriptor                | LUInterfaceDescriptor           |
| libusb_interface                           | LUInterface                     |
| libusb_config_descriptor                   | LUConfigDescriptor              |
| libusb_ss_endpoint_companion_descriptor    | LUSSEndpointCompanionDescriptor |
| libusb_bos_dev_capability_descriptor       | LUBOSDevCapabilityDescriptor    |
| libusb_bos_descriptor                      | LUBOSDescriptor                 |
| libusb_usb_2_0_extension_descriptor        | **Not implemented (yet)**       |
| libusb_ss_usb_device_capability_descriptor | **Not implemented (yet)**       |
| libusb_container_id_descriptor             | **Not implemented (yet)**       |

## Enumerations
Each enumeration value can be accessed by calling a method having the name of the value on the
corresponding class.

For example: `LUEnpointDirectionEnumeration LIBUSB_ENDPOINT_IN`.

| libusb enumeration        | Pharo object                  |
|:--------------------------|:------------------------------|
| libusb_class_code         | LUClassCodeEnumeration        |
| libusb_descriptor_type    | LUDescriptorTypeEnumeration   |
| libusb_endpoint_direction | LUEnpointDirectionEnumeration |
| libusb_transfer_type      | LUTransferTypeEnumeration     |
| libusb_iso_sync_type      | LUIsoSyncTypeEnumeration      |
| libusb_iso_usage_type     | LUIsoUsageTypeEnumeratio      |

## Functions
| libusb function           | LULibusb's message            |
|:--------------------------|:------------------------------|
| libusb_get_device_descriptor | #libusbGetDevice:descriptor: |
| libusb_get_active_config_descriptor | #libusbGetActiveConfigDescriptorForDevice:in: |
| libusb_get_config_descriptor | #libusbGetConfigDescriptorForDevice:at:in: |
| libusb_get_config_descriptor_by_value | #libusbGetConfigDescriptorForDevice:byValue:in: |
| libusb_free_config_descriptor | #libusbFreeConfigDescriptor: |
| libusb_get_ss_endpoint_companion_descriptor | #libusbGetSSEndpointCompanionDescriptorInContext:forEndpointDescriptor:in: |
| libusb_free_ss_endpoint_companion_descriptor | #libusbFreeSSEndpointCompanionDescriptor: |
| libusb_get_bos_descriptor | #libusbGetBOSdescriptorFor:in: |
| libusb_free_bos_descriptor | #libusbFreeBOSdescriptor: |
| libusb_get_usb_2_0_extension_descriptor  | **Not implemented (yet)** |
| libusb_free_usb_2_0_extension_descriptor  | **Not implemented (yet)** |
| libusb_get_ss_usb_device_capability_descriptor | **Not implemented (yet)** |
| libusb_free_ss_usb_device_capability_descriptor | **Not implemented (yet)** |
| libusb_get_container_id_descriptor  | **Not implemented (yet)** |
| libusb_free_container_id_descriptor  | **Not implemented (yet)** |
| libusb_get_string_descriptor_ascii | #libusbGetStringDescriptorAscciForDeviceHandle:at:in:ofLength: |
| libusb_get_descriptor | **Not implemented (yet)** |
| libusb_get_string_descriptor  | **Not implemented (yet)** |