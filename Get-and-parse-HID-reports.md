This page aims to explain how to get and parse hid report. An *hid report* is a byte array that contains data about the device structured as described in the *hid report descriptor*.

## Getting hid reports
`HIDBackend` concrete subclasses provides methods to fetch hid reports. The hid specification defines that there are 3 possible pipes to get reports.

### From the control pipe
The control pipe can be used to fetch reports like this:
```
backend getReportFromControlPipeWithType: reportType id: reportId
```
The specification specify that this method should not be used for high frequency fetching (i.e for a mouse, a keyboard, a joystick, etc...). For high-frequency fetching, the **interrupt in pipe** *should* be prefered.

### From the interrupt in pipe
When you get report controls from the interrupt pipe, you have to see it as a stream of report send by the device stored in a buffer. When you call the method to get the reports, the buffer is returned and flushed.
```
backend getReportFromInterruptInPipeWithType: reportType id: reportId
```

### From the interrupt out pipe
This pipe should be use for low-frequency report fetching.
```
backend getReportFromInterruptOutPipeWithType: reportType id: reportId
```

## Parsing hid reports
```
b := HIDSimulatedBackend vid: 16r1234 pid: 16r5678.

b
	open;
	takeDeviceControl.
	
report := b getReportFromControlPipeWithType: HIDBackend GET_REPORT id: 0.

b reportDescriptor generateReportStructures first parse: report.

b
	releaseDeviceControl;
	close
```

In this example, `b reportDescriptor generateReportStructures first parse: report` returns an array with inside the value of the sensors grouped according to the *report descriptor* description.

For example, the report descriptor of the example is:
```
HIDFakeMouse>>#hidReportDescriptor
	^ HIDReportDescriptor new
			usagePageId: 1; "Generic Desktop Controls"
			usageId: 2; "Mouse"
			collectionType: #Application with: [ :reportDesc |
				reportDesc
					usageId: 1; "Pointer"
					collectionType: #Physical with: [ 
						reportDesc
							usagePageId: 9; "Button"
							usageMinimum: 1;
							usageMaximum: 16;
							logicalMinimum: 0;
							logicalMaximum: 1;
							reportCount: 16;
							reportSize: 1;
							addInputConfiguredBy: [ :input |
								input variable ];
							usagePageId: 1; "Generic Desktop Controls"
							logicalMinimum: -32767;
							logicalMaximum: 32767;
							reportSize: 16;
							reportCount: 2;
							usageId: 16r30; "X"
							usageId: 16r31; "Y"
							addInputConfiguredBy: [ :input |
								input
									variable;
									relative ];
							logicalMinimum: -127;
							logicalMaximum: 127;
							reportSize: 8;
							reportCount: 1;
							usageId: 16r38; "Wheel"
							addInputConfiguredBy: [ :input |
								input
									variable;
									relative ];
							usagePageId: 16rc; "Consumer"
							usageId: 16r238; "Reserved"
							reportCount: 1;
							addInputConfiguredBy: [ :input |
								input
									variable;
									relative ] ] ];
			yourself
```

We get reports like the following:
```
#(#(0 1 0 0 0 0 0 0 0 0 0 0 0 0 0 0) #(-20212 -30359) #(40) #(0))
```

Which means that the button 2 has been pressed (not the others), the position has moved to `-20212,-30359` comparing to the old positon and the wheel moved up  (`40`).