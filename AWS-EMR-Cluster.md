# Objectives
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


# Make It Better

The above job finished within 45 minutes, let's see how to improve the performance.

**Bottlenecks and Optimization**
* The input files are on the internet (S3 remote bucket), it could be faster the files are in the same region of the EMR cluster.
* The much faster way is to download the S3 files to the local HDFS in the cluster.
* Using more powerful machine (higher RAM, SDD instead of EBS) could also reduce the running time.

How to make it running 2X faster than the previous setup?
(The cheapest way maybe download all the files and then just using `wc -l` instead of using hadoop 😄)

## Design

Downloading the file could dramatically increase the running speed, however, it violates the purpose to reuse data in S3 buckets. So the only way now is to increase the power of each instance. In order to get 2X performance, it needs at least 2X powerful than the previous one m4.large. Thus, I choose:

| Model     | vCPU | Mem (GiB) | Networking Perf. | SSD Storage (GB) |
| --------- | ---- | --------- | ---------------- | ---------------- |
| m3.xlarge | 8    | 15        | Up to 10 Gigabit | 80G              |

## Configuration
**Network and hardware**
Availability zone:us-west-2a
Subnet ID:subnet-5715f52e
Master: 1 units
Core: 80 units (10* m3.xlarge)
Task: 48 units (6* m3.xlarge)

## Execution
>Tasks for: s-3EI8X6JSCOHRF, Job 1523821110582_0001  
Task summary: 3210 total tasks - 383 completed, 117 running, 0 failed, 2710 pending, 0 cancelled.  

Now, the number of parallel running tasks doubles from around 50 to almost 120. Cool!

This job finishes after 27 minutes running, which is almost a half of the previous running.
>Tasks for:Job 1523821110582_0001  
Task summary: 3210 total tasks - 3210 completed, 0 running, 0 failed, 0 pending, 0 cancelled.

## Running Log
```
2018-04-15 20:07:14,310 INFO org.apache.hadoop.mapreduce.Job (main): Job job_1523821110582_0001 completed successfully
2018-04-15 20:07:14,466 INFO org.apache.hadoop.mapreduce.Job (main): Counters: 55
	File System Counters
		FILE: Number of bytes read=20517
		FILE: Number of bytes written=546472917
		FILE: Number of read operations=0
		FILE: Number of large read operations=0
		FILE: Number of write operations=0
		HDFS: Number of bytes read=440730
		HDFS: Number of bytes written=0
		HDFS: Number of read operations=3171
		HDFS: Number of large read operations=0
		HDFS: Number of write operations=0
		S3: Number of bytes read=210254398365
		S3: Number of bytes written=648
		S3: Number of read operations=0
		S3: Number of large read operations=0
		S3: Number of write operations=0
	Job Counters 
		Killed map tasks=3
		Launched map tasks=3173
		Launched reduce tasks=39
		Data-local map tasks=3173
		Total time spent by all maps in occupied slots (ms)=5468692365
		Total time spent by all reduces in occupied slots (ms)=3244483620
		Total time spent by all map tasks (ms)=121526497
		Total time spent by all reduce tasks (ms)=36049818
		Total vcore-milliseconds taken by all map tasks=121526497
		Total vcore-milliseconds taken by all reduce tasks=36049818
		Total megabyte-milliseconds taken by all map tasks=174998155680
		Total megabyte-milliseconds taken by all reduce tasks=103823475840
	Map-Reduce Framework
		Map input records=533889812
		Map output records=533889790
		Map output bytes=8008346850
		Map output materialized bytes=2034821
		Input split bytes=440730
		Combine input records=533889790
		Combine output records=3301
		Reduce input groups=33
		Reduce shuffle bytes=2034821
		Reduce input records=3301
		Reduce output records=33
		Spilled Records=6602
		Shuffled Maps =123669
		Failed Shuffles=0
		Merged Map outputs=123669
		GC time elapsed (ms)=1891193
		CPU time spent (ms)=41694260
		Physical memory (bytes) snapshot=2315772375040
		Virtual memory (bytes) snapshot=10434531799040
		Total committed heap usage (bytes)=2227441238016
	Shuffle Errors
		BAD_ID=0
		CONNECTION=0
		IO_ERROR=0
		WRONG_LENGTH=0
		WRONG_MAP=0
		WRONG_REDUCE=0
	File Input Format Counters 
		Bytes Read=210254398365
	File Output Format Counters 
		Bytes Written=648
```

## Result
The MR job output is in S3 bucket `access-log-output`. The files are from `part-r-00000` to `part-r-00038`. After merging these files:
```
2017-09-30	85
2017-10-01	14368780
2017-10-02	16549503
2017-10-03	16960781
2017-10-04	16946224
2017-10-05	16771744
2017-10-06	15571863
2017-10-07	14307579
2017-10-08	14786606
2017-10-09	17524765
2017-10-10	20052298
2017-10-11	19373614
2017-10-12	19278255
2017-10-13	19146386
2017-10-14	17759991
2017-10-15	17487473
2017-10-16	20116080
2017-10-17	20097309
2017-10-18	19183608
2017-10-19	19010848
2017-10-20	17755039
2017-10-21	15376696
2017-10-22	15165334
2017-10-23	18254586
2017-10-24	18111448
2017-10-25	18018861
2017-10-26	17806645
2017-10-27	16435430
2017-10-28	14032539
2017-10-29	13974421
2017-10-30	17094559
2017-10-31	16570390
2017-11-01	50
```

## Conclusion
Besides knowing how many users (IP times) access the localhost website, I could also learn:

* AWS EMR could run MapReduce jobs using files in S3 buckets as input.
* `Instance fleets` is a powerful and cheap way to utilize cloud computing.
* Handle the exception in map jobs.
* Bugs are annoying, but it is good chance to learn.
 