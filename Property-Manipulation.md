## C&#35;

## PowerShell

## Supported Properties

If a value is *No*, the action is not supported and never will be supported. If a value is empty, the operation is not currently supported but will be supported one day.

### Basic Sensor Settings

| Property   | Get | Set |
| ---------- | --- | --- |
| Name       | Yes | Yes |
| ParentTags | Yes | No  |
| Tags       | Yes |     |
| Priority   | Yes | Yes |

### Ping Settings

| Property        | Get | Set |
| --------------- | --- | --- |
| Timeout         | Yes | Yes |
| PingPacketSize  | Yes | Yes
| PingMode        | Yes | Yes |
| PingCount       | Yes | Yes |
| PingDelay       | Yes | Yes |
| AutoAcknowledge | Yes | Yes |

### Sensor Display

| Property       | Get | Set |
| -------------- | --- | --- |
| PrimaryChannel |     |     |
| GraphType      | Yes | Yes |
| StackUnit      |     |     |

### Scanning Interval

| Property          | Get | Set |
| ----------------- | --- | --- |
| InheritInterval   | Yes | Yes |
| Interval          | Yes | Yes |
| IntervalErrorMode | Yes | Yes |