# Firmware
Newer Shimmer3 devices now come with a BLE radio. We are slowly adding support to it. If this support is something you are looking for we suggest testing it out through the use of this FW version:-

https://github.com/ShimmerResearch/shimmer3/releases/tag/LogAndStream_Shimmer3_BLE_v0.16.004

After updating your firmware you will want to **pair the BLE device first**. When pairing using windows, this is distinguishable by seeing the PC label as shown below. 

![](https://github.com/ShimmerEngineering/Shimmer-C-API/assets/9572576/2769fe73-ed40-439f-8483-8c85e8b10f40)

_If the PC label does not show you will need to randomly pick one and check that it is a Bluetooth LE Device as shown below. Note for the time being we do not advice pairing both BLE and Bluetooth classic at the same time_

![image](https://github.com/ShimmerEngineering/Shimmer-C-API/assets/9572576/1646213d-0150-4642-8dd4-d79eddbbd226)


Once that is done retrieve the mac address for said device. 

![image](https://github.com/ShimmerEngineering/Shimmer-C-API/assets/9572576/818b124c-db18-41eb-affb-3a66aaf428fb)

# Shimmer Capture

Using the mac address, shimmer capture can be used to make the BLE connection

![image](https://github.com/ShimmerEngineering/Shimmer-C-API/assets/9572576/1324862a-416a-42cd-ae88-122492374b98)

# Future Work

We aim to get Xamarin supported (e.g. Android/iOS). Should there be any interest please contact support.


