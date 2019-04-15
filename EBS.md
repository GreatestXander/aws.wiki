EBS - 
•	Block storage for EC2 instances.
•	If an EC2 instance goes down, EBS volume does not, and cant be re-attached to a new EC2 intance. 


General Purpose SSD (P2)	
Balances price with performance	3 IOPS/GB and up to 10,000 IOPS.  Bursting up to 3000 IOPS for extended periods 

Provisioned IOPS SSD (IO1)	
I/O intensive application like a database	Up to 20,000 IOPS/volume 

Throughput Optimized HDD (ST1)	
Big Data/ Data Warehousing, Log processing.  Cannot be a boot volume	

Cold HDD (SC1)	
Cheapest.  File servers etc.	
