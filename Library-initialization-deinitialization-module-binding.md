The documentation on this page follow the same structure as the [corresponding libusb documentation page](http://libusb.sourceforge.net/api-1.0/group__lib.html).

## Data Structures
| libusb struct         | Pharo object |
|:----------------------|:-------------|
| struct libusb_version | LUVersion    |

`LUVersion` has a specific view in the GT-inspector to be able to inspect the version in a nice way.

## Typedefs
| libusb typedef                               | Pharo object |
|:---------------------------------------------|:-------------|
| typedef struct libusb_context libusb_context | LUContext    |

## Enumerations
Each enumeration value can be accessed by calling a method having the name of the value on the
corresponding class.

For example: `LULogLevelEnumeration LIBUSB_LOG_LEVEL_DEBUG`.

| libusb enumeration    | Pharo object          |
|:----------------------|:----------------------|
| enum libusb_log_level | LULogLevelEnumeration |

## Functions
| libusb function                                        | LULibusb's message            |
|:-------------------------------------------------------|:------------------------------|
| void libusb_set_debug (libusb_context *ctx, int level) | #libusbSetDebugContext:level: |
| int libusb_init (libusb_context **context)             | #libusbInitContext:           |
| void libusb_exit (struct libusb_context *ctx)          | #libusbExitContext:           |