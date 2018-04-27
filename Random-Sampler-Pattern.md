**Souce Code**: SamplerMR.java

## Initial Size of One Input File
```
ubuntu@ip-172-31-25-109:~/downloads$ fs -ls -h access-log/sample/input
Found 2 items
-rw-r--r--   1 ubuntu supergroup        667 2018-04-15 12:00 access-log/sample/input/index.html
-rw-r--r--   1 ubuntu supergroup      1.8 G 2018-04-14 16:06 access-log/sample/input/localhost_access_log.2017-10-01.ip-40-0-0-214.txt
```

## Files after Sampling
```
ubuntu@ip-172-31-25-109:~/downloads$ fs -ls -h access-log/sample/subsample
Found 17 items
-rw-r--r--   1 ubuntu supergroup          0 2018-04-26 16:42 access-log/sample/subsample/_SUCCESS
-rw-r--r--   1 ubuntu supergroup      1.3 M 2018-04-26 16:41 access-log/sample/subsample/part-m-00000
-rw-r--r--   1 ubuntu supergroup      1.3 M 2018-04-26 16:41 access-log/sample/subsample/part-m-00001
-rw-r--r--   1 ubuntu supergroup      1.3 M 2018-04-26 16:41 access-log/sample/subsample/part-m-00002
-rw-r--r--   1 ubuntu supergroup      1.3 M 2018-04-26 16:41 access-log/sample/subsample/part-m-00003
-rw-r--r--   1 ubuntu supergroup      1.3 M 2018-04-26 16:41 access-log/sample/subsample/part-m-00004
-rw-r--r--   1 ubuntu supergroup      1.3 M 2018-04-26 16:41 access-log/sample/subsample/part-m-00005
-rw-r--r--   1 ubuntu supergroup      1.3 M 2018-04-26 16:41 access-log/sample/subsample/part-m-00006
-rw-r--r--   1 ubuntu supergroup      1.3 M 2018-04-26 16:42 access-log/sample/subsample/part-m-00007
-rw-r--r--   1 ubuntu supergroup      1.3 M 2018-04-26 16:42 access-log/sample/subsample/part-m-00008
-rw-r--r--   1 ubuntu supergroup      1.3 M 2018-04-26 16:42 access-log/sample/subsample/part-m-00009
-rw-r--r--   1 ubuntu supergroup      1.3 M 2018-04-26 16:42 access-log/sample/subsample/part-m-00010
-rw-r--r--   1 ubuntu supergroup      1.3 M 2018-04-26 16:42 access-log/sample/subsample/part-m-00011
-rw-r--r--   1 ubuntu supergroup      1.3 M 2018-04-26 16:42 access-log/sample/subsample/part-m-00012
-rw-r--r--   1 ubuntu supergroup      1.3 M 2018-04-26 16:42 access-log/sample/subsample/part-m-00013
-rw-r--r--   1 ubuntu supergroup    125.7 K 2018-04-26 16:42 access-log/sample/subsample/part-m-00014
-rw-r--r--   1 ubuntu supergroup         30 2018-04-26 16:42 access-log/sample/subsample/part-m-00015
```

## MapRedcue Job
```
$ hadoop jar SamplerMR.jar SamplerMR access-log/sample/input access-log/sample/subsample
2018-04-26 16:41:12,236 INFO client.RMProxy: Connecting to ResourceManager at /0.0.0.0:8032
2018-04-26 16:41:12,713 INFO mapreduce.JobResourceUploader: Disabling Erasure Coding for path: /tmp/hadoop-yarn/staging/ubuntu/.staging/job_1524785569004_0003
2018-04-26 16:41:12,965 INFO input.FileInputFormat: Total input files to process : 2
2018-04-26 16:41:13,010 WARN hdfs.DataStreamer: Caught exception
java.lang.InterruptedException
	at java.lang.Object.wait(Native Method)
	at java.lang.Thread.join(Thread.java:1252)
	at java.lang.Thread.join(Thread.java:1326)
	at org.apache.hadoop.hdfs.DataStreamer.closeResponder(DataStreamer.java:986)
	at org.apache.hadoop.hdfs.DataStreamer.endBlock(DataStreamer.java:640)
	at org.apache.hadoop.hdfs.DataStreamer.run(DataStreamer.java:810)
2018-04-26 16:41:13,439 INFO mapreduce.JobSubmitter: number of splits:16
2018-04-26 16:41:13,474 INFO Configuration.deprecation: yarn.resourcemanager.system-metrics-publisher.enabled is deprecated. Instead, use yarn.system-metrics-publisher.enabled
2018-04-26 16:41:13,629 INFO mapreduce.JobSubmitter: Submitting tokens for job: job_1524785569004_0003
2018-04-26 16:41:13,631 INFO mapreduce.JobSubmitter: Executing with tokens: []
2018-04-26 16:41:13,852 INFO conf.Configuration: resource-types.xml not found
2018-04-26 16:41:13,852 INFO resource.ResourceUtils: Unable to find 'resource-types.xml'.
2018-04-26 16:41:13,931 INFO impl.YarnClientImpl: Submitted application application_1524785569004_0003
2018-04-26 16:41:13,967 INFO mapreduce.Job: The url to track the job: http://ip-172-31-25-109.us-west-2.compute.internal:8088/proxy/application_1524785569004_0003/
2018-04-26 16:41:13,967 INFO mapreduce.Job: Running job: job_1524785569004_0003
2018-04-26 16:41:21,151 INFO mapreduce.Job: Job job_1524785569004_0003 running in uber mode : false
2018-04-26 16:41:21,152 INFO mapreduce.Job:  map 0% reduce 0%
2018-04-26 16:41:28,234 INFO mapreduce.Job:  map 6% reduce 0%
2018-04-26 16:41:34,291 INFO mapreduce.Job:  map 13% reduce 0%
2018-04-26 16:41:39,342 INFO mapreduce.Job:  map 19% reduce 0%
2018-04-26 16:41:43,368 INFO mapreduce.Job:  map 25% reduce 0%
2018-04-26 16:41:48,396 INFO mapreduce.Job:  map 31% reduce 0%
2018-04-26 16:41:54,428 INFO mapreduce.Job:  map 38% reduce 0%
2018-04-26 16:42:00,466 INFO mapreduce.Job:  map 44% reduce 0%
2018-04-26 16:42:05,500 INFO mapreduce.Job:  map 50% reduce 0%
2018-04-26 16:42:12,530 INFO mapreduce.Job:  map 56% reduce 0%
2018-04-26 16:42:17,558 INFO mapreduce.Job:  map 63% reduce 0%
2018-04-26 16:42:23,598 INFO mapreduce.Job:  map 69% reduce 0%
2018-04-26 16:42:28,632 INFO mapreduce.Job:  map 75% reduce 0%
2018-04-26 16:42:34,654 INFO mapreduce.Job:  map 81% reduce 0%
2018-04-26 16:42:40,680 INFO mapreduce.Job:  map 88% reduce 0%
2018-04-26 16:42:44,703 INFO mapreduce.Job:  map 94% reduce 0%
2018-04-26 16:42:48,726 INFO mapreduce.Job:  map 100% reduce 0%
2018-04-26 16:42:49,734 INFO mapreduce.Job: Job job_1524785569004_0003 completed successfully
2018-04-26 16:42:49,834 INFO mapreduce.Job: Counters: 32
	File System Counters
		FILE: Number of bytes read=0
		FILE: Number of bytes written=3289446
		FILE: Number of read operations=0
		FILE: Number of large read operations=0
		FILE: Number of write operations=0
		HDFS: Number of bytes read=1892598390
		HDFS: Number of bytes written=18916287
		HDFS: Number of read operations=112
		HDFS: Number of large read operations=0
		HDFS: Number of write operations=32
	Job Counters 
		Launched map tasks=16
		Data-local map tasks=16
		Total time spent by all maps in occupied slots (ms)=208140
		Total time spent by all reduces in occupied slots (ms)=0
		Total time spent by all map tasks (ms)=69380
		Total vcore-milliseconds taken by all map tasks=69380
		Total megabyte-milliseconds taken by all map tasks=213135360
	Map-Reduce Framework
		Map input records=4788998
		Map output records=47747
		Input split bytes=2713
		Spilled Records=0
		Failed Shuffles=0
		Merged Map outputs=0
		GC time elapsed (ms)=1502
		CPU time spent (ms)=30070
		Physical memory (bytes) snapshot=3591888896
		Virtual memory (bytes) snapshot=70906081280
		Total committed heap usage (bytes)=2603089920
		Peak Map Physical memory (bytes)=245743616
		Peak Map Virtual memory (bytes)=4438781952
	File Input Format Counters 
		Bytes Read=1892595677
	File Output Format Counters 
		Bytes Written=18916287
```
---

## Too Small and Too Many Output Files?

### Problem: 
The output sample files are too small (1.3M) and too many (93*15=1395), which is not efficient for future analysis using MapReduce.

### Solutions

1. CombineFileInputFormat
2. Merge these small files in reducer task (Try)

```
$ fs -ls -h access-log/sample/merge
Found 2 items
-rw-r--r--   1 ubuntu supergroup          0 2018-04-26 17:38 access-log/sample/merge/_SUCCESS
-rw-r--r--   1 ubuntu supergroup     18.1 M 2018-04-26 17:38 access-log/sample/merge/part-r-00000
```
Succeed in the local test, so move to the cloud to get the real sample of all the data.

## Get Sample of Full Data using AWS EMR
Modify the source code to get the sample of all the data using AWS EMR, and put the merged output to S3.

*Parameters to run the EMR job*:
```
JAR location : s3://neu-is/big-data/SamplerMR.jar
Arguments : SamplerMR -D mapreduce.output.basename=access_log_sample s3://cloudacl/access_log s3://neu-is/big-data/sample
```

**Summary**:
* 3178 tasks, 2.3 hours
* High S3 read, low S3 write 
* (Very) Low HDFS IO
* One output file: 1.9GB

Note: The output file is more than 1G so it is better to compress (gzip) to reduce the size even more.
