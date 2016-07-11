The documentation on this page follow the same structure as the [corresponding libusb documentation page](http://libusb.sourceforge.net/api-1.0/group__syncio.html#).

## Functions
| libusb function           | LULibusb's message            |
|:--------------------------|:------------------------------|
| libusb_control_transfer   | #libusbControlTransferFor:requestType:request:setupPacketValueField:setupPacketIndexField:data:setupPacketFieldLength:timeout: |
| libusb_bulk_transfer      | #libusbBulkTransferFor:endpoint:data:length:numberOfByteTransferred:timeout: |
| libusb_interrupt_transfer | #libusbInterruptTransferFor:endpoint:data:length:numberOfByteTransferred:timeout: |