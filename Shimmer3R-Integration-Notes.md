# Bluetooth Advertising ID
For most all cases we currently advice using Shimmer3R-XXXX-BT, we reserve Shimmer3R-XXXX-BLE, for Bluetooth Low Energy (communication).
![image](https://github.com/user-attachments/assets/36e8922e-6d65-4776-9744-ea94514a710a)

# Pairing
Pairing via 1234 key is no longer required for the Shimmer3R. As part of the connection process you will be prompted to pair, but you won't require a pairing key.

# Comport Retrieval
![image](https://github.com/user-attachments/assets/8df66567-e139-4d45-ae2f-935f5a137bb7)

# Code
There is no change in classes when using the Shimmer3R, you can continue to use ShimmerLogAndStreamSystemSerialPort.class
```
ShimmerLogAndStreamSystemSerialPort ShimmerDevice = new ShimmerLogAndStreamSystemSerialPort("Shimmer", "COM36");
```

