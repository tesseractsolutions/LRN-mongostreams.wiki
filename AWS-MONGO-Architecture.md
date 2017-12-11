****Contents****

* Current System	
* Volumes	
* Instances	
* Architecture	
* Proposed System	
* Immediate Approach	
* Volumes	
* Instances	
* Advantages	
* Efforts	
* Volumes and Instances specification	
* Intermediate Approach	
* Volumes	
* Instances	
* Advantages	
* Efforts	
* Volumes and Instances specification	
* Futuristic Approach	
* Volumes and Instances specification	
* Annexure	
* On-demand instance price link	
* Reserved Instance Price link	
* MongoDB Performance	

**Current System**

| Volumes |
|  ---  |

| Volume Type | General Purpose(GP2) SSD |
|  ---      | ---  |
| Volume Size |	          3 TB |
| Max. IOPS/Volume |	  10000 |
| Max. Throughput/volume |  160 MB/s 
| Max IOPs/Instance | 80000 |
| Max.Throughput/Instance |  1750 MB/s |
| Cost per GB-month |	  $0.1 |
|  ---      | ---  |

|Instances|
|  ---  | 

|Instance Type|  RAM  |  Cost per month(on-demand)|  Cost/month(no upfront cost)(Reserved for 1Year) | Saving over on-demand in (%)|
|  ---        | ---   |          ---              |            ---               |           ---               | 
|D2.xlarge    | 30.5GB|	    $0.69/hr = $496.8     |   $0.402/hr= $293.46	 |              42%            |


**Architecture**

![architecture](https://github.com/tesseractsolutions/LRN-mongostreams/blob/image/architecture.png)

****Proposed System****

**Immediate Approach**

![immediate approach](https://github.com/tesseractsolutions/LRN-mongostreams/blob/image/immediateapproach.png)

	 
| Volumes |
|  ---  |  

| Volume Type |	           Provisioned IOPs SSD(io1) |
|  ---  |  ---  |
| Volume Size |	           2.4 TB |
| Max. IOPS/Volume |	   20000 |
| Max. Throughput/volume | 320 MB/s |
| Max IOPs/Instance |	   80000 |
| Max. Throughput/Instance |   1750 MB/s |
|Cost per(GB-month) |	   $1.25 + 0.065/IOPs-month |
|  ---  |  ---  |

| Instances |
|  ---  |

| Instance Type |  RAM | Cost per month(on-demand) | Cost/month(no upfront cost)(Reserved for 1Year) |   Saving over on-demand in (%) |
|  ---        | ---   |          ---              |            ---               |           ---               |                                                          
| R4.2xlarge |  61 GB |	 $0.532/hr= $383.04	 |          $0.336/hr= $241.92	 |               37%      |



**Advantages**
1)	R4 instances are recommended for in-memory analytics
2)	High memory provides high throughput of data.
3)	Separating data, logs and journal improves the disk level performance.
4)	Replication provides redundancy and increases data availability. With multiple copies of data on different database servers, replication provides a level of fault tolerance against the loss of a single database server.
5)	MongoDB native driver is relatively faster than that of Mongoose which will speed up the data retrieve process.

**Efforts**
1)	Create two EC2 instances with 3 volumes each. Refer below diagram for the instances and volume specification.
2)	One instance will work as a primary and another as a secondary.
3)	We will take a backup of existing primary database and restore that into new primary instance.
4)	Separating data, logs and journal on separate volumes.
5)	Create a replica set.
6)	Initiate a data backup Process from secondary instance.
7)	Replace Mongoose with MongoDB native driver to connect to MongoDB to speed up the process

****Volumes and Instances specification****
 
| **Instance** |
|  ---        | 

| Type |  R4.2xlarge |
|  ---        | ---   |  
| Memory	    |  61 GB|

|**Volumes**|
|  ---        | 

|             |              Type	       |            Size |
|  ---        |   ---        |   ---        |              
| Data	      |         Provisioned IOPs  |	    2TB  |
| Vol 2 & Vol 3 (Logs & Journal) |	 GP2	      |           100 GB / volume |


**Intermediate Approach**

![intermediate approach](https://github.com/tesseractsolutions/LRN-mongostreams/blob/image/intermediateapproach.png)

|**Volumes**|
|  ---        | 

| Volume Type |	           Provisioned IOPs SSD(io1) |
|  ---        |   ---        | 
| Volume Size	       |    3.8 TB |
| Max. IOPS/Volume	|   20000 |
| Max. Throughput/volume |	   320 MB/s |
| Max IOPs/Instance	  | 80000 |
| Max. Throughput/Instance |  1750 MB/s |
| Cost per GB-month |	          $1.25 + 0.065/IOPs-month |

|**Instances**|
|  ---        | 

| Instance Type	| RAM	| Cost per month(on-demand) |	Cost/month(no upfront cost) (Reserved for 1Year)|   	Saving over on-demand in (%) |
|  ---        |   ---        |   ---        |   ---        |   ---        |                                  
| R4.xlarge |     30 GB |	    $0.266/hr= $192.52	   |         $0.168/hr= $122.64	   |                 37% |



**Advantages**
1)	R4 instances are recommended for in-memory analytics
2)	High memory provides high throughput of data.
3)	Separating data, logs and journal improves the disk level performance.
4)	Sharding divides the data set and distributes the data over multiple servers. These multiple servers are known as shards. Sharding distributes data over multiple shards so it reduces the number of operations for each shard. Each shard processes fewer operations since the size of the cluster is increased and as a result the cluster can increase capacity and throughput.
5)Replace Mongoose with MongoDB native driver to connect to MongoDB to speed up the process

**Efforts**
1)	Create 3 EC2 instances with 3 volumes each. One as a primary instance and two as sharded instances. Specification for the same is given below.
2)	Create one more EC2 instance as a config server
3)	Take a backup of existing primary database and restore it into new primary server.
4)	Create a sharded cluster with primary node and 2 secondary nodes.
5)	Separating data, logs and journal on separate volumes on primary node.
6)	Configuring config server
7)	Replace Mongoose with MongoDB native driver to connect to MongoDB to speed up the process

****Volumes and Instances specification****
 
|**Instance**|
|  ---        | 

| Type	 | R4.xlarge |
|  ---        |   ---        | 
| Memory |	 30 GB / Instance |

|**Volumes**|
|  ---        | 

|	      |                     Type	    |              Size |
|  ---        |   ---        |   ---        | 
| Data       |               	Provisioned IOPs |	1TB / volume |
|Vol 2 & Vol 3 (Logs & Journal)	GP2	          |    100 GB / volume |

**Futuristic Approach**

![Futuristic](https://github.com/tesseractsolutions/LRN-mongostreams/blob/image/futuristic.png) 

****Volumes and Instances specification****
 
| Instance |
|  ---        | 

| Type	     | R4.2xlarge |
|  ---        |  ---        | 
| Memory |	 30 GB / Instance |

| Volumes |
|  ---        | 

|	      |                     Type	        |           Size |
|  ---        |   ---        |   ---        | 
| Data	                   |      Provisioned IOPs |	2TB / volume |
| Vol 2 & Vol 3 (Logs & Journal)	|    GP2	 |               100 GB / volume |


****Annexure****

**On-demand instance price link**

https://aws.amazon.com/ec2/pricing/on-demand/
https://aws.amazon.com/blogs/aws/amazon-ec2-new-i2-instance-type-available-now/

**Reserved Instance Price link**

https://aws.amazon.com/ec2/pricing/reserved-instances/pricing/

**MongoDB Performance**

https://www.mongodb.com/blog/post/maximizing-mongodb-performance-on-aws

