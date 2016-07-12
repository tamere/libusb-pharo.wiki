The documentation on this page follow the same structure as the [corresponding libusb documentation page](http://libusb.sourceforge.net/api-1.0/group__hotplug.html).

## Macros
| libusb macro             | LULibusb class's message  |
|:-------------------------|:--------------------------|
| LIBUSB_HOTPLUG_MATCH_ANY | #LIBUSB_HOTPLUG_MATCH_ANY |

## Typedefs
| libusb typedef                 | Pharo object      |
|:-------------------------------|:------------------|
| libusb_hotplug_callback_handle | Integer           |
| libusb_hotplug_callback_fn     | LUHotplugCallback |

## Enumerations
Each enumeration value can be accessed by calling a method having the name of the value on the
corresponding class.

For example: `LUHotplugFlagEnumeration LIBUSB_HOTPLUG_NO_FLAGS`.

| libusb enumeration    | Pharo object              |
|:----------------------|:--------------------------|
| libusb_hotplug_flag   | LUHotplugFlagEnumeration  |
| libusb_hotplug_event  | LUHotplugEventEnumeration |

## Functions
| libusb function                    | LULibusb's message            |
|:-----------------------------------|:------------------------------|
| libusb_hotplug_register_callback   | `#libusbHotplugRegisterCallbackForContext:events:flags:vendorId:productId:deviceClass:callback:userData:handle:` |
| libusb_hotplug_deregister_callback | `#libusbHotplugDeregisterCallbackForContext:handle:` |