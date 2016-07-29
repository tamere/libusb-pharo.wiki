This page describe how the parsing is done. This is mainly written for developers who would like to understand how the parsing works to eventually extend it.

When a report descriptor is parsed, it is done in 2 steps:

1. Item parsing
2. Objects parsing

## Item parsing
According to the [HID spec](http://www.usb.org/developers/hidpage/HID1_11.pdf) (section 6.2.2), data in a report descriptor are structured using the concept of "item". An item is a block of data with a header. Still according to the specification, there are 2 kinds of items:

1. Short items
2. Long items

Since the specification do not use long items (they are reserved for future use), their format is not detailed here (have a look at [HID spec](http://www.usb.org/developers/hidpage/HID1_11.pdf) section 6.2.2.3).

### Short item format
According to section 6.2.2.2 of the [HID spec](http://www.usb.org/developers/hidpage/HID1_11.pdf), short items are formated as follow:

| Byte | Purpose |
|:-----|:--------|
| 0    | Header  |
| 1 - 4| Data    |

### HIDItemParser
`HIDShortItemParser` and `HIDLongItemParser` are the classes that parse respectively short items and long items from a byte stream. `HIDReportDescriptorItemsParser` uses instances of these two classes to parse a byte stream holding a report descriptor. The result of `HIDReportDescriptorItemsParser>>#parse:` is a list of `HIDShortItem` and `HIDLongItem`.

## Objects parsing
Once the items are parsed, the `HumanInterfaceDevice` package creates `HIDObject`s. These objects are not defined by the specification. This is just a concept added to be able to represent type/tag combination in an object-oriented way.

For example, an `HIDShortItem` with the type `1` and the tag `2` will create an `HIDLogicalMaximum` object.

### HIDReportDescriptorParser
The `HIDReportDescriptorParser` provides the `#parse:` methods that generate an array of `HIDObject`s from a stream of byte (this object inherit from `HIDReportDescriptorItemsParser` and calls its super class `#parse:` message on the stream and then convert these `HIDItem`s as `HIDObject`s.