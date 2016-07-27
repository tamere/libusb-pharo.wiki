The [HID specification](http://www.usb.org/developers/hidpage/HID1_11.pdf) defines the concept of *report descriptor*. A *report descriptor* is a structured byte array that defines how a [*report*](https://github.com/tamerescrl/libusb-pharo/wiki/About-HID-reports) is structured.

## Does it matter for me as a user of *HumanInterfaceDevice* package?
Yes! Some devices as the *PS3 controller* have their *report descriptor* removed but are really hid devices.
For such devices, you must find the *report descriptor* on the internet or by doing retro-engineering (which is not detailed here) and [build a report descriptor](https://github.com/tamerescrl/libusb-pharo/wiki/Generating-HID-report-descriptor) using the API to be able to interpret [reports](https://github.com/tamerescrl/libusb-pharo/wiki/About-HID-reports) of such devices.

## Example
The following example shows an example of *report descriptor* taken from the [HID specification](http://www.usb.org/developers/hidpage/HID1_11.pdf).
```
0x05, 0x01,                    // USAGE_PAGE (Generic Desktop)
0x09, 0x02,                    // USAGE (Mouse)
0xa1, 0x01,                    // COLLECTION (Application)
0x09, 0x01,                    //   USAGE (Pointer)
0xa1, 0x00,                    //   COLLECTION (Physical)
0x05, 0x09,                    //     USAGE_PAGE (Button)
0x19, 0x01,                    //     USAGE_MINIMUM (Button 1)
0x29, 0x03,                    //     USAGE_MAXIMUM (Button 3)
0x15, 0x00,                    //     LOGICAL_MINIMUM (0)
0x25, 0x01,                    //     LOGICAL_MAXIMUM (1)
0x95, 0x03,                    //     REPORT_COUNT (3)
0x75, 0x01,                    //     REPORT_SIZE (1)
0x81, 0x02,                    //     INPUT (Data,Var,Abs)
0x95, 0x01,                    //     REPORT_COUNT (1)
0x75, 0x05,                    //     REPORT_SIZE (5)
0x81, 0x03,                    //     INPUT (Cnst,Var,Abs)
0x05, 0x01,                    //     USAGE_PAGE (Generic Desktop)
0x09, 0x30,                    //     USAGE (X)
0x09, 0x31,                    //     USAGE (Y)
0x15, 0x81,                    //     LOGICAL_MINIMUM (-127)
0x25, 0x7f,                    //     LOGICAL_MAXIMUM (127)
0x75, 0x08,                    //     REPORT_SIZE (8)
0x95, 0x02,                    //     REPORT_COUNT (2)
0x81, 0x06,                    //     INPUT (Data,Var,Rel)
0xc0,                          //   END_COLLECTION
0xc0                           // END_COLLECTION
```

By reading this descriptor, you know that:
- The 3 bits of the first byte contains the buttons states. Note: `REPORT_SIZE (1)` gives the size of the current element in bit(s). Here elements have a size of 1 bit (`REPORT_SIZE (1)`) and there are 3 elements (`REPORT_COUNT (3)`).
```
0x05, 0x09,                    //     USAGE_PAGE (Button)
0x19, 0x01,                    //     USAGE_MINIMUM (Button 1)
0x29, 0x03,                    //     USAGE_MAXIMUM (Button 3)
0x15, 0x00,                    //     LOGICAL_MINIMUM (0)
0x25, 0x01,                    //     LOGICAL_MAXIMUM (1)
0x95, 0x03,                    //     REPORT_COUNT (3)
0x75, 0x01,                    //     REPORT_SIZE (1)
0x81, 0x02,                    //     INPUT (Data,Var,Abs)
```
- The 5 other bits of the first byte contains constant values (`INPUT (Cnst,Var,Abs)`) (used for padding).
```
0x95, 0x01,                    //     REPORT_COUNT (1)
0x75, 0x05,                    //     REPORT_SIZE (5)
0x81, 0x03,                    //     INPUT (Cnst,Var,Abs)
```
- The second byte contains the **X axis** value and the third byte contains the **Y axis** value. The *report descriptor* also specify that these values are signed integers between -127 `LOGICAL_MINIMUM (-127)` and 127 `LOGICAL_MAXIMUM (127)` and that they are relative `INPUT (Data,Var,Rel)` (meaning that the value get is relative to the preceding value).
```
0x05, 0x01,                    //     USAGE_PAGE (Generic Desktop)
0x09, 0x30,                    //     USAGE (X)
0x09, 0x31,                    //     USAGE (Y)
0x15, 0x81,                    //     LOGICAL_MINIMUM (-127)
0x25, 0x7f,                    //     LOGICAL_MAXIMUM (127)
0x75, 0x08,                    //     REPORT_SIZE (8)
0x95, 0x02,                    //     REPORT_COUNT (2)
0x81, 0x06,                    //     INPUT (Data,Var,Rel)
```

## Remarks:
- The [HID specification](http://www.usb.org/developers/hidpage/HID1_11.pdf) specify that HID report do not define an encodage for non-integer values.
- All value are either unsigned integers or signed integers.
- For more information about *report descriptor*, please have a look at the [HID specification](http://www.usb.org/developers/hidpage/HID1_11.pdf) at **section 6.2.2**.