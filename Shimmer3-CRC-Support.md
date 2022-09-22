CRC support is added to Shimmer3 via firmware Logandstream version 0.13.7 and above. By default CRC is disabled. If you require CRC support it has to be enabled every time you connect to a Shimmer device. The method WriteCRCMode can be used to disable, or enable 1 byte or 2 bytes CRC.

Two examples are included to help users. The first ShimmerCapture will allow you to enable/disable crc once you've connected to the Shimmer3 device.
![image](https://user-images.githubusercontent.com/2862032/191748765-b121ff15-4110-46c0-9382-e90a71769de6.png)

The second example ShimmerConsoleAppExample shows how to enable crc via the constructor.

