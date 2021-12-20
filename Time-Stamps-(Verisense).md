Timestamp - This is the timestamp from the device's internal clock.

System Timestamp - This is the timestamp that is recorded when a Bluetooth packet is received.

System Timestamp Plot - This is calculated using a fixed offset that is obtained from the first packet received via the formula: Offset = SystemTimestamp - Timestamp.


Note: all timestamps are extrapolated backwards to account for every sample in each packet received.