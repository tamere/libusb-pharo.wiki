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