First build the shimmer capture application using visual studio 

![](https://github.com/ShimmerEngineering/Shimmer-C-API/blob/master/Resources/img/Shimmer_Capture_Build.PNG)

, copy the contents from the build to a directory in your Ubuntu operating system. 

![](https://github.com/ShimmerEngineering/Shimmer-C-API/blob/master/Resources/img/Shimmer_Capture_Ubuntu.PNG)

Open bluetooth manager and pair the Shimmer device
![](https://github.com/ShimmerEngineering/Shimmer-C-API/blob/master/Resources/img/Pairing_PT1.PNG)
![](https://github.com/ShimmerEngineering/Shimmer-C-API/blob/master/Resources/img/Pairing_PT2.PNG)

Connect to the Shimmer device Serial Port via Bluetooth Manager
![](https://github.com/ShimmerEngineering/Shimmer-C-API/blob/master/Resources/img/Bluetooth_Manager_Serial_Port.PNG)

Once connected take note of the device serial port
![](https://github.com/ShimmerEngineering/Shimmer-C-API/blob/master/Resources/img/Dev_Serial_Port.PNG)

Run the Shimmer Capture application using Mono, in this example the following mono version is being used
![](https://github.com/ShimmerEngineering/Shimmer-C-API/blob/master/Resources/img/Mono_Version.PNG)

The command is sudo mono ShimmerCapturexxx.exe. Once the application launches set the com port and press the connect button
![](https://github.com/ShimmerEngineering/Shimmer-C-API/blob/master/Resources/img/Shimmer_Capture_RFComm.PNG)
![](https://github.com/ShimmerEngineering/Shimmer-C-API/blob/master/Resources/img/Shimmer_Capture_Running.PNG)

Should you not have bluetooth manager the following command line tools can also help
```
sudo bluetoothctl
sudo killall rfcomm
sudo rfcomm connect /dev/rfcomm0 20:16:10:24:29:77 1 &
