# Questions
* How many visits per day?
* What is the busiest hour?
* Which top 10 countries have most total visits?

# A Glance at the Data

`Access Log`  
**198.91.166.34** - - **[25/Oct/2017:23:24:41 +0000]** "GET /axis2/services/WebFilteringService/getCategoryByUrl?app=chrome_webfilter&ver=0.19.7.1&url=https%3A//play.google.com/store/apps/details%3Fid%3Dcom.google.android.youtube%26hl%3Den&**cat=computer-information** HTTP/1.1" 200 133 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/61.0.3163.100 Safari/537.36"  
**73.52.177.231** - - **[25/Oct/2017:23:28:57 +0000]** "GET /axis2/services/WebFilteringService/getCategoryByUrl?app=chrome_antiporn&ver=0.19.7.1&url=https%3A//www.amazon.com/gp/video/detail/B01LXFBBNV/ref%3Dpd_cbs_318_1&**cat=shopping** HTTP/1.1" 200 133 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/62.0.3202.62 Safari/537.36"

# Analysis
1. Extract the interested fields: IP, Date, Cat
2. Map IP -> Geoinformation
3. Aggragation by day, hour, country

# Pig Processing

**Souce Code**: `aggr.pig`

**Execution using MapReduce Engine**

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

# Hive Analysis

Here is the structure of the partition table `hive> desc access_log_partitioned;`
```
country             	string              	                    
dt                  	timestamp           	                    
cat                 	string              	                    
count               	int                 	                    
d                   	date                	                    
	 	 
# Partition Information	 	 
# col_name            	data_type           	comment             
d                   	date
```

And some sample records:
```
BO	2017-09-30 23:00:00	social-networking	2	2017-09-30
EC	2017-09-30 23:00:00	educational-institution	1	2017-09-30
GB	2017-09-30 23:00:00	unknown	1	2017-09-30
US	2017-09-30 23:00:00	search-engine	1	2017-09-30
US	2017-09-30 23:00:00	business-and-economy	3	2017-09-30
MA	2017-09-30 23:00:00	content-delivery-network	1	2017-09-30
MY	2017-09-30 23:00:00	unknown	2	2017-09-30
MX	2017-09-30 23:00:00	unknown	1	2017-09-30
US	2017-09-30 23:00:00	shopping	1	2017-09-30
CA	2017-09-30 23:00:00	research-reference	1	2017-09-30
```

## How many visits per day?
```sql
select d, sum(count) from access_log_partitioned group by d order by d;
```

```
MapReduce Jobs Launched: 
Stage-Stage-1: Map: 1  Reduce: 1   Cumulative CPU: 7.37 sec   HDFS Read: 106280680 HDFS Write: 901 SUCCESS
Stage-Stage-2: Map: 1  Reduce: 1   Cumulative CPU: 3.46 sec   HDFS Read: 6430 HDFS Write: 1131 SUCCESS
Total MapReduce CPU Time Spent: 10 seconds 830 msec
OK
2017-09-30	85
2017-10-01	14339144
2017-10-02	16512951
2017-10-03	16925291
2017-10-04	16910908
2017-10-05	16730374
2017-10-06	15530652
2017-10-07	14269510
2017-10-08	14752002
2017-10-09	17487247
2017-10-10	20013993
2017-10-11	19331226
2017-10-12	19232466
2017-10-13	19102088
2017-10-14	17720183
2017-10-15	17445980
2017-10-16	20074808
2017-10-17	20052138
2017-10-18	19141494
2017-10-19	18967594
2017-10-20	17711539
2017-10-21	15345248
2017-10-22	15116395
2017-10-23	18212291
2017-10-24	18061024
2017-10-25	17973108
2017-10-26	17766064
2017-10-27	16394004
2017-10-28	13993784
2017-10-29	13934136
2017-10-30	17047771
2017-10-31	16525742
2017-11-01	50
Time taken: 47.109 seconds, Fetched: 33 row(s)
```

## What is the busiest hour?
```sql
select hour(dt), sum(count) as ct from access_log_partitioned group by hour(dt)
order by ct desc limit 1;
```
```
MapReduce Total cumulative CPU time: 3 seconds 130 msec
Ended Job = job_1524803915024_0002
MapReduce Jobs Launched: 
Stage-Stage-1: Map: 1  Reduce: 1   Cumulative CPU: 11.06 sec   HDFS Read: 106280703 HDFS Write: 644 SUCCESS
Stage-Stage-2: Map: 1  Reduce: 1   Cumulative CPU: 3.13 sec   HDFS Read: 6243 HDFS Write: 111 SUCCESS
Total MapReduce CPU Time Spent: 14 seconds 190 msec
OK
16	27671406
Time taken: 63.47 seconds, Fetched: 1 row(s)
```

## Which top 10 countries have most total visits?
```sql
select country, sum(count) as s from access_log_partitioned group by country order by s desc limit 10;
```

```
MapReduce Jobs Launched: 
Stage-Stage-1: Map: 1  Reduce: 1   Cumulative CPU: 10.03 sec   HDFS Read: 106280696 HDFS Write: 5417 SUCCESS
Stage-Stage-2: Map: 1  Reduce: 1   Cumulative CPU: 5.28 sec   HDFS Read: 11123 HDFS Write: 327 SUCCESS
Total MapReduce CPU Time Spent: 15 seconds 310 msec
OK
US	90079276
PE	85283216
PH	50572854
MX	23807685
CO	21391952
IT	18015359
BO	17605652
VE	14599674
EC	12835092
AR	12022976
Time taken: 67.37 seconds, Fetched: 10 row(s)
```