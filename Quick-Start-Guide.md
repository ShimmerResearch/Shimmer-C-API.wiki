## Steps to run MultiVerisense example in Visual Studio

1. Copy the link and clone the repository (Github Desktop is being used in the example below)

![image3](https://user-images.githubusercontent.com/87511087/169959003-2c4fbefe-6edb-43bc-bde0-5a4444f6ccda.png)

![image4](https://user-images.githubusercontent.com/87511087/169959017-625869b3-d61b-4c3c-a9c2-5558c4cdcd10.png)

2. Open the ShimmerBLEAPI.sln using Visual Studio

![image1](https://user-images.githubusercontent.com/87511087/169957971-0edf0dcb-0fc7-43a1-8029-90e7a3855e60.png)

3. Build and deploy MultiVerisenseExample.UWP

![image2](https://user-images.githubusercontent.com/87511087/169959139-26da2aac-d51f-4c80-aeb5-1ca1a014de5c.png)

![image5](https://user-images.githubusercontent.com/87511087/169959283-ee505726-66d0-4e91-aec4-189b4c9c2eee.png)

4. Scan the devices, if the device is already paired, proceed to step 6

![image6](https://user-images.githubusercontent.com/87511087/169959849-56e43d1b-800a-4bfc-9d0e-3eecccf0fa4e.png)

5. Pair the Verisense device through bluetooth settings (the default pairing key is 123456)

![image8](https://user-images.githubusercontent.com/87511087/169963620-edb9aa59-5be6-43d5-97b2-ee071cdb9d91.png)

6. Connect and start streaming

![image7](https://user-images.githubusercontent.com/87511087/169960270-b133c52b-43d6-4625-b011-1e7185fc50e7.png)

7. Data Sync

![data sync](https://user-images.githubusercontent.com/87511087/170428799-5466ba7a-ae1b-4e8b-a7f7-ad791665eb9c.png)

8. After the data sync is completed, note the bin file directory above

9. Open command prompt and navigate to the directory where the VerisenseFileParserPC.jar is located (Shimmer-C-API > ShimmerBLE > FileParser)

![cmd1](https://user-images.githubusercontent.com/87511087/170429754-f1eb3bc8-6c40-49af-9b8c-2077ba11fbac.png)

10. Run `java -jar VerisenseFileParserPC.jar <path> <optional arguments>` in the command prompt 

![cmd2](https://user-images.githubusercontent.com/87511087/170430811-6d9ccc9c-f432-455e-9cac-8d6466ac1f81.png)

11. After the parsing is completed, a new folder containing the parsed files is added

![cmd3](https://user-images.githubusercontent.com/87511087/170431532-3a08babe-5066-49c2-9284-30b10863b996.png)

12. For more details regarding the file parser and parsed file, can see [file parser](https://github.com/ShimmerEngineering/Shimmer-C-API/blob/master/ShimmerBLE/FileParser/README.md)



