### Timestamp (ShimmerConfiguration.SignalNames.TIMESTAMP)
For RAW, this is the timestamp from the device's internal clock.

### Timestamp (ShimmerConfiguration.SignalNames.TIMESTAMP)
For CAL, this is the timestamp from the device's internal clock in milliseconds. The first packet starts at 0ms.

### System Timestamp (ShimmerConfiguration.SignalNames.SYSTEM_TIMESTAMP)
This is calculated from the following _FirstSystemTimeStampValue + calibratedTS_

_Where:-_ 

_FirstSystemTimeStampValue_ is (DateTime.UtcNow - UnixEpoch).TotalMilliseconds of the first packet received

_calibratedTS_ is the Timestamp CAL mentioned above