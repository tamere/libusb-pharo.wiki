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
		false ].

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

Once the message "Stopped event polling." appears, you can safely execute the two following lines to deregister the callback and exit the context.
```
context deregisterHotplugCallbackFromHandle: callBackHandle.
context exit.
```