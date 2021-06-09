1. Create LRS Storage Account with Hierarchical namespace selected as Yes in US East.
![](https://github.com/yogitasn/seattlepaidparking/blob/master/Documentation/DataLake.PNG)

2. Add directories for the raw and processed files. Also, create a transaction optimized fileshare with quota set to max 512 GB.
* raw-> historical
* raw -> delta
* raw -> processed 
* processed->ParkingOutput
* processed-> BlockfaceOutput
* processed-> HistoricalParkingOutput
* processed-> DeltaOutput

![](https://github.com/yogitasn/seattlepaidparking/blob/master/Documentation/SeattleDataLake.gif)



