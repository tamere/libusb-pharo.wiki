The documentation on this page follow the same structure as the [corresponding libusb documentation page](http://libusb.sourceforge.net/api-1.0/group__syncio.html#).

## Functions
| libusb function                                                              | LULibusb's message            |
|:-----------------------------------------------------------------------------|:------------------------------|
| int libusb_control_transfer (libusb_device_handle *dev_handle, uint8_t bmRequestType, uint8_t bRequest, uint16_t wValue, uint16_t wIndex, unsigned char *data, uint16_t wLength, unsigned int timeout) | #libusbControlTransferFor:requestType:request:setupPacketValueField:setupPacketIndexField:data:setupPacketFieldLength:timeout: |
| int libusb_bulk_transfer (struct libusb_device_handle *dev_handle, unsigned char endpoint, unsigned char *data, int length, int *transferred, unsigned int timeout) | #libusbBulkTransferFor:endpoint:data:length:numberOfByteTransferred:timeout: |
| int libusb_interrupt_transfer (struct libusb_device_handle *dev_handle, unsigned char endpoint, unsigned char *data, int length, int *transferred, unsigned int timeout) | #libusbInterruptTransferFor:endpoint:data:length:numberOfByteTransferred:timeout: |