First build the shimmer capture application using visual studio 

![](https://github.com/ShimmerEngineering/Shimmer-C-API/blob/master/Resources/img/Shimmer_Capture_Build)

, copy the contents from the build to a directory in your Ubuntu operating system. 

![](https://github.com/ShimmerEngineering/Shimmer-C-API/blob/master/Resources/img/Shimmer_Capture_Ubuntu)

Open bluetooth manager and pair the Shimmer device
![](https://github.com/ShimmerEngineering/Shimmer-C-API/blob/master/Resources/img/Pairing_PT1)
![](https://github.com/ShimmerEngineering/Shimmer-C-API/blob/master/Resources/img/Pairing_PT2)

Connect to the Shimmer device via Bluetooth Manager
![](https://github.com/ShimmerEngineering/Shimmer-C-API/blob/master/Resources/img/Bluetooth_Manager_Serial_Port.PNG)

Once connected take note of the device serial port
![](https://github.com/ShimmerEngineering/Shimmer-C-API/blob/master/Resources/img/Dev_Serial_Port)

Run the Shimmer Capture application using Mono, in this example the following mono version is being used
![](https://github.com/ShimmerEngineering/Shimmer-C-API/blob/master/Resources/img/Mono_Version)

The command is sudo mono ShimmerCapturexxx.exe once the application launches set the com port and press the connect button
![](https://github.com/ShimmerEngineering/Shimmer-C-API/blob/master/Resources/img/Shimmer_Capture_RFComm)
![](https://github.com/ShimmerEngineering/Shimmer-C-API/blob/master/Resources/img/Shimmer_Capture_Running)


