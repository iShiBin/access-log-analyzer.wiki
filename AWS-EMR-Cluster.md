# Objective
* Answer the question: How many users visited this website each day?
* Learn how to use EMR cluster to run MapReduce using S3 as the input source.
* Learn how to optimize the configuration of EMR for a big amount of data.

# First Try

## EMR Configure
In order to compare, I use the same EC2 instance type (m4.large) as the single node.

**Configuration details**
Release label:emr-5.13.0
Hadoop distribution:Amazon 2.8.3
Applications:Ganglia 3.7.2, Hive 2.3.2, Hue 4.1.0, Mahout 0.13.0, Pig 0.17.0, Tez 0.8.4
Log URI:s3://aws-logs-742780509958-us-west-2/elasticmapreduce/

**Network and hardware**
Master: 1 m4.large
Core: 2 m4.large

## Steps to Run
1. Create a new 'Custom JAR' `step` in this cluster.
2. Upload `AccessLogMR.jar` to the bucket (s3://neu-is/big-data/AccessLogMR.jar), and choose it as the custom JAR
3. Enter the 'Arguments': `AccessLogMR s3://cloudacl/access_log s3://neu-is/big-data/access-log-output`

## Tasks Status
It takes 1 hour to complete 22% of the tasks.
>Tasks for: s-1FRU0NULHGUS8, Job 1523766339627_0003  
Task summary: 3174 total tasks - 701 completed, 5 running, 0 failed, 2468 pending, 0 canceled.

So, I need to upgrade the hardware of this cluster.

# Make It Work

**Network and Hardware**
Availability zone:us-west-2a
Subnet ID: subnet-5715f52e
Master: Running 1 units
Core: Running 12 (10 Requested)
Task: Running 4 (2 Requested)

## Tasks Status
It takes 30 minutes to finish 17% of the tasks.
>Tasks for: s-1KZF07HQNM5KQ, Job 1523806108293_0001
Task summary: 3176 total tasks - 538 completed, 12 running, 0 failed, 2626 pending, 0 canceled.

The estimation is to take 3 hours to finish all the tasks. It is better but still too long if I want it to be completed within 2 hours.

**Observation**
The number of running tasks in parallel is roughly equal to the number of core and task nodes in the cluster. So is it only one task running per machine? (This is `NOT GOOD` since each machine has 4 CPU cores and 8G RAM.)

**Bottlenecks and Proposals**
* The input files are on the internet, it could be much faster they are in my S3 buckets in the same region with my EMR cluster or even download them to the local HDFS in the cluster.
* The hardware is EBS rather than SDD in the cluster. Upgrade it to better hardware having more RAM and with SDD.
