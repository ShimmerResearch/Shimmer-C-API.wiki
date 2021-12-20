Data is streamed to the shimmer device as a stream of bytes, due to transmission loss, random bytes might go missing from the stream leading to malformed packets. In order to differentiate malformed packets from correct packets there is a check which will compare timestamps between packets. The check is shown below.

Within the ShimmerBluetooth class there is a variable called mEnableTimeStampAlignmentCheck which can be set to true which will do the following test:-

```
                lower limit      upper limit    
                     |                |
---------------------------------------------> time
     |                        |  
Time stamp 1             Time stamp 2
```
The implementation of this can be found in the ShimmerBluetooth class as shown below, NOTE that due to the tight limits of the check this WILL NOT work in high transmission loss scenarios, in those cases either reduce the sampling rate to an appropriate value which minimizes transmission loss or increase the limits below:-
```
        /// <summary>
        /// This checks whether the time stamp has increased correctly
        /// </summary>
        /// <param name="timeStamp2"> This is the most recent timestamp</param>
        /// <param name="timeStamp1"> this is the previously received timestamp</param>
        /// <returns></returns>
        public bool packetTimeStampChecker(int timeStamp2, int timeStamp1)
        {
            int upperLimit = ADCRawSamplingRateValue + (int)(ADCRawSamplingRateValue * 0.05);
            int lowerLimit = ADCRawSamplingRateValue - (int)(ADCRawSamplingRateValue * 0.05);
            if ((timeStamp2 - timeStamp1) < 0)
            {
                timeStamp2 = timeStamp2 + TimeStampPacketRawMaxValue;

            }
            int difference = timeStamp2 - timeStamp1;
            if ((difference) > lowerLimit && (difference) < upperLimit)
            {
                return true;
            }
            else
            {
                System.Console.WriteLine(difference);
            }
            return false;
        }
```