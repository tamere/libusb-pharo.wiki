Libusb provides the possibility to react to hotplug notifications (i.e. events generated when a device is plugged/unplugged).

The Pharo library provides two methods to react to plugged device event and unplugged device event:
- `LUContext>>#registerDeviceArrivedCallback:withFlags:vendorId:productId:deviceClass:userDataHandle:`
- `LUContext>>#registerDeviceLeftCallback:withFlags:vendorId:productId:deviceClass:userDataHandle:`

## Quick example
```
"Here we define the actions to do when an event spawn."
c:= LUHotplugCallback block: [ :ctxt :device : event :userData |
		Transcript
			show: (device idProduct libusbHexStringOfLength: 4);
			show: $:;
			show: (device idProduct libusbHexStringOfLength: 4); cr;
			show: event;
			cr.
		false ]. "If returns true, it deregisters the function automatically after it has been executed.

context := LUContext new.
callBackHandle := context
			registerDeviceArrivedCallback: c
			withFlags: LUHotplugFlagEnumeration LIBUSB_HOTPLUG_NO_FLAGS
			vendorId: 16r054c "Replace this with your device's vid."
			productId: 16r0268 "Replace this with your device's pid."
			deviceClass: LULibusb LIBUSB_HOTPLUG_MATCH_ANY "We're not looking for specific class."
			userDataHandle: nil. "We don't provide additional data to the callback."

[
	10 timesRepeat: [ 
		[ context handleEventsCompleted ] 
			on: LUError
			do: [ :err |
				"An error is raised if no event is available, here we just print it."
				Transcript show: err asString; cr ].
		2 seconds wait ].
	UIManager inform: 'Stopped event polling.'
] fork.
```

If you plugged your device once, your `Transcript` should shows something like this:
```
LUError: LIBUSB_ERROR_INTERRUPTED - System call interrupted (perhaps due to signal)
LUError: LIBUSB_ERROR_INTERRUPTED - System call interrupted (perhaps due to signal)
LUError: LIBUSB_ERROR_INTERRUPTED - System call interrupted (perhaps due to signal)
0x0268:0x0268
a LUHotplugEventEnumeration(#LIBUSB_HOTPLUG_EVENT_DEVICE_ARRIVED)
LUError: LIBUSB_ERROR_INTERRUPTED - System call interrupted (perhaps due to signal)
LUError: LIBUSB_ERROR_INTERRUPTED - System call interrupted (perhaps due to signal)
LUError: LIBUSB_ERROR_INTERRUPTED - System call interrupted (perhaps due to signal)
LUError: LIBUSB_ERROR_INTERRUPTED - System call interrupted (perhaps due to signal)
LUError: LIBUSB_ERROR_INTERRUPTED - System call interrupted (perhaps due to signal)
LUError: LIBUSB_ERROR_INTERRUPTED - System call interrupted (perhaps due to signal)
```

Once the message "Stopped event polling." appears, you can safely execute the two following lines to deregister the callback and exit the context.
```
context deregisterHotplugCallbackFromHandle: callBackHandle.
context exit.
```

## Returning true or false in the callback's block?
[Libusb documentation](http://libusb.sourceforge.net/api-1.0/group__hotplug.html#ga3d45c3fdf4d2e47a007fe2d9463b3f7f) specifies that **if the callback function returns true, it will be deregistered, else it will not**. So, beware of what your block returns!.

## Passing user's data to the callback
It is possible to pass additional data to the callback. To do that, you need your data to be external and pass the handle to the registering function.

```
c:= LUHotplugCallback block: [ :ctxt :device : event :userData |
		Transcript
			show: (device idProduct libusbHexStringOfLength: 4);
			show: $:;
			show: (device idProduct libusbHexStringOfLength: 4); cr;
			show: event; cr;
			show: (FFIExternalArray fromHandle: userData type: 'int' size: 1); cr.
		false ].

context := LUContext new.
context logLevelDebug.
userData := FFIExternalArray externalNewType: 'int' size: 1.
userData
	at: 1 put: 42.
callBackHandle := context
			registerDeviceArrivedCallback: c
			withFlags: LUHotplugFlagEnumeration LIBUSB_HOTPLUG_NO_FLAGS
			vendorId: 16r054c
			productId: 16r0268
			deviceClass: LULibusb LIBUSB_HOTPLUG_MATCH_ANY
			userDataHandle: userData getHandle.

[
	10 timesRepeat: [ 
		[context handleEventsCompleted] 
			on: LUError
			do: [ :err |
				"An error is raised if no event is available, here we just print it."
				Transcript show: err asString; cr ].
		2 seconds wait ].
	UIManager inform: 'Stopped event polling.'
] fork.
```

Once the message "Stopped event polling." appears, you can safely execute the three following lines to free the array, deregister the callback and exit the context.
```
userData free.
context deregisterHotplugCallbackFromHandle: callBackHandle.
context exit.
```