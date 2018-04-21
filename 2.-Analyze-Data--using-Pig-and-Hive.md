# Questions
* How many visits per day?
* What is the busiest hour?
* Which countries have more than average of the total visits?

# A Glance at the Sample Data

`Access Log`  
**198.91.166.34** - - **[25/Oct/2017:23:24:41 +0000]** "GET /axis2/services/WebFilteringService/getCategoryByUrl?app=chrome_webfilter&ver=0.19.7.1&url=https%3A//play.google.com/store/apps/details%3Fid%3Dcom.google.android.youtube%26hl%3Den&**cat=computer-information** HTTP/1.1" 200 133 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/61.0.3163.100 Safari/537.36"  
**73.52.177.231** - - **[25/Oct/2017:23:28:57 +0000]** "GET /axis2/services/WebFilteringService/getCategoryByUrl?app=chrome_antiporn&ver=0.19.7.1&url=https%3A//www.amazon.com/gp/video/detail/B01LXFBBNV/ref%3Dpd_cbs_318_1&**cat=shopping** HTTP/1.1" 200 133 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/62.0.3202.62 Safari/537.36"

# Analysis
1. Extract the interested fields: IP, Date, Cat
2. Map IP -> Geoinformation (
3. Aggragation by day, hour, country

# Pig Processing
## Source Code
todo: refer to the source code.

## Data Preparation
* 

## Execution using MapReduce Engine

Use the sample data:
```
$ pig -f aggr.pig -param INPUT=cloudacl/access_log -param OUTPUT=cloudacl/output
SLF4J: Class path contains multiple SLF4J bindings.
SLF4J: Found binding in [jar:file:/home/hadoop/hadoop-2.9.0/share/hadoop/common/lib/slf4j-log4j12-1.7.25.jar!/org/slf4j/impl/StaticLoggerBinder.class]
SLF4J: Found binding in [jar:file:/home/hadoop/tez-0.7.0/lib/slf4j-log4j12-1.7.5.jar!/org/slf4j/impl/StaticLoggerBinder.class]
...
2018-04-18 23:37:15,845 [main] INFO  org.apache.pig.tools.pigstats.mapreduce.SimplePigStats - Script Statistics: 

HadoopVersion	PigVersion	UserId	StartedAt	FinishedAt	Features
2.9.0	0.17.0	hadoop	2018-04-18 23:36:00	2018-04-18 23:37:15	GROUP_BY,FILTER

Success!

Job Stats (time in seconds):
JobId	Maps	Reduces	MaxMapTime	MinMapTime	AvgMapTime	MedianMapTime	MaxReduceTime	MinReduceTime	AvgReduceTime	MedianReducetime	Alias	Feature	Outputs
job_1523981317615_0003	1	1	20	20	20	20	7	7	7	7	a,b,c,d,e,f,g	GROUP_BY,COMBINER	hdfs://localhost:9000/user/hadoop/cloudacl/output,

Input(s):
Successfully read 150896 records (79648809 bytes) from: "hdfs://localhost:9000/user/hadoop/cloudacl/access_log"

Output(s):
Successfully stored 26687 records (1124935 bytes) in: "hdfs://localhost:9000/user/hadoop/cloudacl/output"

Counters:
Total records written : 26687
Total bytes written : 1124935
Spillable Memory Manager spill count : 0
Total bags proactively spilled: 0
Total records proactively spilled: 0

Job DAG:
job_1523981317615_0003
```
