## Steps to run VerisenseConfigureAndSyncConsole in Linux

1. Download the repository

![linux1](https://user-images.githubusercontent.com/87511087/170645417-b8dbaa54-bbc3-4cab-972a-8ad3c798504d.png)

2. Ensure .NET is installed, otherwise can refer to this [guide](https://docs.microsoft.com/en-us/dotnet/core/install/linux-ubuntu) for how to install .NET

3. Open ShimmerBLE/ShimmerBLEAPI/ShimmerBLEAPI.csproj and update PropertyChanged.Fody version from 2.6.0 to 3.4.0

![linux2](https://user-images.githubusercontent.com/87511087/170645623-c4cb5ffe-fb31-4f41-98a2-c35f24e85855.png)

4. Pair the Verisense device using command `bluetoothctl pair <Mac Address>` (the default pairing key is 123456). Note that you can run `bluetoothctl scan on` to scan and get the mac address.

![pair1](https://user-images.githubusercontent.com/87511087/170648487-524870f9-9121-45bb-83fc-ea3cf9a9d2a5.png)

![scan1](https://user-images.githubusercontent.com/87511087/170648911-c578c250-95dc-4cdf-bbe1-2b9076a6b658.png)

5. Navigate to ShimmerBLE/ConsoleTools/VerisenseConfigureAndSyncConsole in the terminal

![linux3](https://user-images.githubusercontent.com/87511087/170646249-726f501b-16a2-4cff-b3ef-b3f8815fbc29.png)

6. Run `dotnet run <uuid> DATA_SYNC` to sync the Verisense device. You can get the uuid from the mac address e.g. the uuid is 00000000-0000-0000-0000-d02b463da2bb when the mac address is D0:2B:46:3D:A2:BB.

![data sync1](https://user-images.githubusercontent.com/87511087/170650433-f11225ca-b9d6-4ad9-8cf2-cce4ae59e573.png)

8. After the data sync is completed, a bin file directory is being created

![binfile1](https://user-images.githubusercontent.com/87511087/170650927-d87527d1-30cc-4905-a3f5-a71fe2fa9b5c.png)

9. Navigate to the directory where the VerisenseFileParserPC.jar is located (Shimmer-C-API > ShimmerBLE > FileParser)

![terminal1](https://user-images.githubusercontent.com/87511087/170651153-dba23967-2e61-476c-ab5e-cdc4060aef71.png)

10. Run `java -jar VerisenseFileParserPC.jar <path> <optional arguments>` in the command prompt 

![fileparser1](https://user-images.githubusercontent.com/87511087/170651360-ac02c3d7-2031-473c-a2b7-95ce7d9fd557.png)

11. After the parsing is completed, a new folder containing the parsed files is added

![cmd3](https://user-images.githubusercontent.com/87511087/170431532-3a08babe-5066-49c2-9284-30b10863b996.png)

12. For more details regarding the file parser and parsed file, can see [file parser](https://github.com/ShimmerEngineering/Shimmer-C-API/blob/master/ShimmerBLE/FileParser/README.md)



