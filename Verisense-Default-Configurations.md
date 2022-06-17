See list of default configurations below which can be used to configure the Verisense device using this API further info can be found [here](https://github.com/ShimmerEngineering/Shimmer-C-API/blob/master/ShimmerBLE/ShimmerBLEAPI/Devices/VerisenseDevice.cs) in the Default Verisense Configuration class. This [example](https://github.com/ShimmerEngineering/Shimmer-C-API/tree/master/ShimmerBLE/ConsoleTools/VerisenseConfigureAndSyncConsole) shows how to use said configurations when connecting to the device.

| Default Configuration | Configuration|
| ------------- | ------------- |
| ACCEL1 | SensorLIS2DW12 - 16G, 25Hz, Using Low Power, Lower Power Mode 1 |
| ACCEL2_GYRO  | SensorLSM6DS3 - Accel 16G, Gyro 2000deg/s, 26Hz, Threshold 1 |
| GSR_BATT_ACCEL1 | GSR and Battery, 51.2Hz, GSR Auto Range. Accel (SensorLIS2DW12) at 8G, 25Hz, Using Low Power, Lower Power Mode 1 |
| GSR_BATT | GSR and Battery, 51.2Hz, GSR Auto Range |
| PPG | Red Green IR Blue Leds enabled, 50 Hz, Sample Average = 1, Range 4, 420us Pulse Width  |