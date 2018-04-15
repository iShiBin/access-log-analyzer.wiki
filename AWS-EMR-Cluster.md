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

**Network and hardware**
Availability zone:us-west-2a
Subnet ID:subnet-5715f52e
Master: Running 1 units
Core: Running 40 units (10 m4.large)
Task: Running 24 units (6 m4.large)

## Tasks Status
>Tasks for: s-3K942X4NA4G0F, Job 1523813863666_0001  
Task summary: 3190 total tasks - 2061 completed, 46 running, 0 failed, 1083 pending, 0 cancelled.  

* The number of running tasks in parallel is around 46 - 61 according to my observation, which means each core node (task node) could run approximately 3 to 4 maps since there are 16 machines in total. (10 core nodes and 6 task nodes)
* It only takes less than 35 minutes to finish 65% of the tasks, which means it is about 7 times faster than the single node mode.

After 45 minutes running, the job completed but with some failed tasks.
>Tasks for: s-3K942X4NA4G0F, Job 1523813863666_0001  
Task summary: 3190 total tasks - 3169 completed, 0 running, 1 failed, 0 pending, 20 canceled.

## Running Log
This job actually failed on task `m_003170` as mentioned in [Issue #5](https://github.com/iShiBin/access-log-analyzer/issues/5 )
```
...
2018-04-15 18:23:40,923 INFO org.apache.hadoop.mapreduce.Job (main):  map 99% reduce 26%
2018-04-15 18:23:59,971 INFO org.apache.hadoop.mapreduce.Job (main): Task Id : attempt_1523813863666_0001_m_003170_0, Status : FAILED
2018-04-15 18:24:00,994 INFO org.apache.hadoop.mapreduce.Job (main):  map 100% reduce 26%
2018-04-15 18:24:09,016 INFO org.apache.hadoop.mapreduce.Job (main): Task Id : attempt_1523813863666_0001_m_003170_1, Status : FAILED
2018-04-15 18:24:13,024 INFO org.apache.hadoop.mapreduce.Job (main):  map 100% reduce 28%
2018-04-15 18:24:14,026 INFO org.apache.hadoop.mapreduce.Job (main):  map 100% reduce 30%
2018-04-15 18:24:15,029 INFO org.apache.hadoop.mapreduce.Job (main):  map 100% reduce 32%
2018-04-15 18:24:17,034 INFO org.apache.hadoop.mapreduce.Job (main): Task Id : attempt_1523813863666_0001_m_003170_2, Status : FAILED
2018-04-15 18:24:19,038 INFO org.apache.hadoop.mapreduce.Job (main):  map 100% reduce 33%
2018-04-15 18:24:25,056 INFO org.apache.hadoop.mapreduce.Job (main):  map 100% reduce 16%
2018-04-15 18:24:26,059 INFO org.apache.hadoop.mapreduce.Job (main):  map 100% reduce 100%
2018-04-15 18:24:26,063 INFO org.apache.hadoop.mapreduce.Job (main): Job job_1523813863666_0001 failed with state FAILED due to: Task failed task_1523813863666_0001_m_003170
Job failed as tasks failed. failedMaps:1 failedReduces:0

2018-04-15 18:24:26,323 INFO org.apache.hadoop.mapreduce.Job (main): Counters: 46
	File System Counters
		FILE: Number of bytes read=0
		FILE: Number of bytes written=536630038
		FILE: Number of read operations=0
		FILE: Number of large read operations=0
		FILE: Number of write operations=0
		HDFS: Number of bytes read=440491
		HDFS: Number of bytes written=0
		HDFS: Number of read operations=3169
		HDFS: Number of large read operations=0
		HDFS: Number of write operations=0
		S3: Number of bytes read=210247603045
		S3: Number of bytes written=0
		S3: Number of read operations=0
		S3: Number of large read operations=0
		S3: Number of write operations=0
	Job Counters 
		Failed map tasks=4
		Killed map tasks=4
		Killed reduce tasks=19
		Launched map tasks=3176
		Launched reduce tasks=19
		Other local map tasks=3
		Data-local map tasks=3173
		Total time spent by all maps in occupied slots (ms)=4731844464
		Total time spent by all reduces in occupied slots (ms)=2936581440
		Total time spent by all map tasks (ms)=98580093
		Total time spent by all reduce tasks (ms)=30589390
		Total vcore-milliseconds taken by all map tasks=98580093
		Total vcore-milliseconds taken by all reduce tasks=30589390
		Total megabyte-milliseconds taken by all map tasks=151419022848
		Total megabyte-milliseconds taken by all reduce tasks=93970606080
	Map-Reduce Framework
		Map input records=533873008
		Map output records=533873008
		Map output bytes=8008095120
		Map output materialized bytes=1019444
		Input split bytes=440491
		Combine input records=533873008
		Combine output records=3299
		Spilled Records=3299
		Failed Shuffles=0
		Merged Map outputs=0
		GC time elapsed (ms)=1984288
		CPU time spent (ms)=30649380
		Physical memory (bytes) snapshot=2156431638528
		Virtual memory (bytes) snapshot=10474847567872
		Total committed heap usage (bytes)=1949629939712
	File Input Format Counters 
		Bytes Read=210247603045
```

It doesn't necessary to re-run this job after bug fix. So moving on!


