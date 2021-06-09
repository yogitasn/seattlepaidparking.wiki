The Spark cluster for this project consists of 1 master node and 8 worker nodes (i.e., 9 AWS EC2 instances). Before starting with this setup, it was helpful to create a personal list of cluster nodes' public* and private IPs for personal reference.

| Name| Instances | Description| Resource| 
| ------------- | ------------- |  -- | -- |
| 1 Master| |Handles resource allocation|1 Driver: 14.0 GB Memory, 4 Cores, 0.75 DBU|
| 7 Workers| |Run executors that do the work|28.0-98.0 GB Memory, 8-28 Cores, 1.5-5.25 DBU|
