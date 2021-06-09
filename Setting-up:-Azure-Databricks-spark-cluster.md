* Provision Azure Databricks in the US East region

* Create a spark cluster with Runtime version: 7.3 LTS. Make sure to select 'Spot Instances' beside Max Workers to save the cost

The Spark cluster for this project consists of 1 master node and 7 worker nodes 

| Name| Cluster Version| Description| Resource| 
| ------------- | ------------- |  -- | -- |
| 1 Master| 7.3 LTS |Handles resource allocation|1 Driver: 14.0 GB Memory, 4 Cores, 0.75 DBU|
| 7 Workers| 7.3 LTS |Run executors that do the work|28.0-98.0 GB Memory, 8-28 Cores, 1.5-5.25 DBU|

![](https://github.com/yogitasn/seattlepaidparking/blob/master/Documentation/ClusterScreenshot.PNG)

* Instructions to install .whl file is provided in the data processing folder
![](https://github.com/yogitasn/seattlepaidparking/blob/master/Documentation/whlscreenshot.PNG)