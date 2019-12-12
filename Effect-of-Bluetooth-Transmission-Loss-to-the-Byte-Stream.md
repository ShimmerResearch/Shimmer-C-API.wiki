```
                lower limit      upper limit    
                     |                |
---------------------------------------------> time
     |                        |  
Time stamp 1             Time stamp 2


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