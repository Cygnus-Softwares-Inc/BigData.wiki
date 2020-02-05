# **Spark Performance Tuning**

Spark itself is a fast, distributed processing engine. As per the official documentation, Spark is 100x faster compared to traditional Map-Reduce processing. Another motivation of using Spark is the ease of use. You work with Apache Spark using any of your favorite programming language such as Scala, Java, Python, R, etc.
 
I will benchmark spark in several scenarios for the spark to perform. I will create a source table and target table. Source table is partitioned by date and hour. The target table is partitioned only by date.

## Scenario - 1
### Dataset used: 57M	

In this scenario I will run the spark-submit with the default properties. I will create a python script which will contain the process of removing duplicates and moving data from source table to target table. I submitted the query using the command. 

`spark-submit  spark_test.py`

Spark engine created **24 tasks** for reading and processing the data and **200 tasks** for writing the data into the target table. Totally spark took **6m 32s**.


## Scenario - 2
### Dataset used: 57M	

In this scenario I will run the spark-submit with the following executer and driver configuration properties.

`queue peak_analytics`<br>
`executor-memory 30g`<br>
`executor-cores 8`<br>
`driver-memory 30g `<br>
`driver-cores 6`<br>

I will create a python script which will contain the process of removing duplicates and moving data from source table to target table. I submitted the query using the command

`spark-submit --queue peak_analytics --executor-memory 30g --executor-cores 8 --driver-memory 30g --driver-cores 6 spark_test.py`

Spark engine created **24 tasks** for reading and processing the data and **200 tasks** for writing the data into the target table. 

Totally spark took **7m 35s**. It is **20% increased** from default execution time.

## Scenario - 3
### Dataset used: 57M	

In this scenario I will run the spark-submit with the reduced executer and driver configuration properties.

`queue peak_analytics`<br>
`executor-memory 8g `<br>
`executor-cores 16 `<br>
`driver-memory 8g `<br>
`driver-cores 16`<br>

I will create a python script which will contain the process of removing duplicates and moving data from source table to target table. I submitted the query using the command

`spark-submit --queue peak_analytics --executor-memory 8g --executor-cores 16 --driver-memory 8g --driver-cores 16 spark_test.py`


Spark engine created **24 tasks** for reading and processing the data and **200 tasks** for writing the data into the target table. 

Totally spark took **7m 01s**. It is **15% increased** from default execution time.

## Scenario - 4
### Dataset used: 57M	

In this scenario I will run the spark-submit with the further reduced executer and driver configuration properties

`queue peak_analytics`<br>
`executor-memory 2g`<br>
`executor-cores 4`<br>
`driver-memory 2g`<br>
`driver-cores 4`<br>

 I will create a python script which will contain the process of removing duplicates and moving data from source table to target table. I submitted the query using the command

`spark-submit --queue peak_analytics --executor-memory 2g --executor-cores 4 --driver-memory 2g --driver-cores 4 spark_test.py`

Spark engine created **24 tasks** for reading and processing the data and **200 tasks** for writing the data into the target table. 

Totally spark took **6m 45s**. It is **11% increased** from default execution time.

## Scenario - 5
### Dataset used: 57M	

In this scenario I will run the spark-submit with the further reduced executer and driver configuration and other several performance improving properties mentioned in various blogs.

`queue peak_analytics`<br>
`executor-memory 8g`<br>
`executor-cores 16`<br>
`driver-memory 4g`<br>
`driver-cores 8`<br>
`conf "spark.sql.cbo.enabled=true"`<br>
`conf "spark.scaas.log.level=job"`<br>
`conf "spark.yarn.maxAppAttempts=2"`<br>
`conf "spark.executor.heartbeatInterval=30s"`<br>
`conf "spark.dynamicAllocation.executorIdleTimeout=180"`<br>
`conf "spark.dynamicAllocation.initialExecutors=50"`<br>
`conf "spark.dynamicAllocation.minExecutors=50"`<br>
`conf "spark.dynamicAllocation.maxExecutors=300"`<br>
`conf "spark.speculation=true"`<br>
`conf "spark.speculation.interval=100ms"`<br>
`conf "spark.speculation.multiplier=1.5"`<br>
`conf "spark.speculation.quantile=0.75"`<br>
`conf "spark.sql.broadcastTimeout=48000"`<br>
`conf "spark.yarn.max.executor.failures=100"`<br>
`conf "spark.yarn.am.memoryOverhead=5120"`<br>
`conf "spark.driver.maxResultSize=10g"`<br>
`conf "spark.memory.fraction=0.6"`<br>
`conf "spark.memory.storageFraction=0.5"`<br>
`conf "spark.default.parallelism=2000"`<br>
`conf "spark.sql.shuffle.partitions=2000"`<br>
`conf "spark.network.timeout=2400s"`<br>
`conf "spark.shuffle.io.retryWait=600s"`<br>
`conf "spark.rpc.askTimeout=5400s"`<br>

I will create a python script which will contain the process of removing duplicates and moving data from source table to target table. I submitted the query using the command

`spark-submit --queue peak_analytics --executor-memory 8g --executor-cores 16 --driver-memory 8g --driver-cores 16 --conf "spark.sql.cbo.enabled=true" --conf "spark.scaas.log.level=job" --conf "spark.yarn.maxAppAttempts=2" --conf "spark.executor.heartbeatInterval=30s"  --conf "spark.dynamicAllocation.executorIdleTimeout=180" --conf "spark.dynamicAllocation.initialExecutors=50" --conf "spark.dynamicAllocation.minExecutors=50" --conf "spark.dynamicAllocation.maxExecutors=300" --conf "spark.speculation=true" --conf "spark.speculation.interval=100ms" --conf "spark.speculation.multiplier=1.5" --conf "spark.speculation.quantile=0.75" --conf "spark.sql.broadcastTimeout=48000" --conf "spark.yarn.max.executor.failures=100" --conf "spark.yarn.am.memoryOverhead=5120" --conf "spark.driver.maxResultSize=10g" --conf "spark.memory.fraction=0.6" --conf "spark.memory.storageFraction=0.5" --conf "spark.default.parallelism=2000" --conf "spark.sql.shuffle.partitions=2000" --conf "spark.network.timeout=2400s" --conf "spark.shuffle.io.retryWait=600s" --conf "spark.rpc.askTimeout=5400s"  --conf "hive.exec.dynamic.partition.mode=nonstrict" spark_test.py`

Spark engine created **24 tasks** for reading and processing the data and **2000 tasks** for writing the data into the target table.

Totally spark took **38m 20s**.It is **85% increased** from default execution time.

## Scenario - 6
### Dataset used: 57M	

In this scenario I will run the spark-submit with the further reduced executer and driver configuration and other several performance improving properties mentioned in various blogs and changing the **spark.sql.shuffle.partitions=10**.

`queue peak_analytics`<br>
`executor-memory 8g`<br>
`executor-cores 16`<br>
`driver-memory 8g`<br>
`driver-cores 16`<br>
`conf "spark.sql.cbo.enabled=true"`<br>
`conf "spark.scaas.log.level=job"`<br>
`conf "spark.yarn.maxAppAttempts=2"`<br>
`conf "spark.executor.heartbeatInterval=30s"`<br>
`conf "spark.dynamicAllocation.executorIdleTimeout=180"`<br>
`conf "spark.dynamicAllocation.initialExecutors=50"`<br>
`conf "spark.dynamicAllocation.minExecutors=50"`<br>
`conf "spark.dynamicAllocation.maxExecutors=300"`<br>
`conf "spark.speculation=true"`<br>
`conf "spark.speculation.interval=100ms"`<br>
`conf "spark.speculation.multiplier=1.5"`<br>
`conf "spark.speculation.quantile=0.75"`<br>
`conf "spark.sql.broadcastTimeout=48000"`<br>
`conf "spark.yarn.max.executor.failures=100"`<br>
`conf "spark.yarn.am.memoryOverhead=5120"`<br>
`conf "spark.driver.maxResultSize=10g"`<br>
`conf "spark.memory.fraction=0.6"`<br>
`conf "spark.memory.storageFraction=0.5"`<br>
`conf "spark.default.parallelism=2000"`<br>
`conf "spark.sql.shuffle.partitions=10"`<br>
`conf "spark.network.timeout=2400s"`<br>
`conf "spark.shuffle.io.retryWait=600s"`<br>
`conf "spark.rpc.askTimeout=5400s"`<br>

I will create a python script which will contain the process of removing duplicates and moving data from source table to target table. I submitted the query using the command

`spark-submit --queue peak_analytics --executor-memory 8g --executor-cores 16 --driver-memory 8g --driver-cores 16  --conf "spark.sql.cbo.enabled=true" --conf "spark.scaas.log.level=job" --conf "spark.yarn.maxAppAttempts=2" --conf "spark.executor.heartbeatInterval=30s"  --conf "spark.dynamicAllocation.executorIdleTimeout=180" --conf "spark.dynamicAllocation.initialExecutors=50" --conf "spark.dynamicAllocation.minExecutors=50" --conf "spark.dynamicAllocation.maxExecutors=300" --conf "spark.speculation=true" --conf "spark.speculation.interval=100ms" --conf "spark.speculation.multiplier=1.5" --conf "spark.speculation.quantile=0.75" --conf "spark.sql.broadcastTimeout=48000" --conf "spark.yarn.max.executor.failures=100" --conf "spark.yarn.am.memoryOverhead=5120" --conf "spark.driver.maxResultSize=10g" --conf "spark.memory.fraction=0.6" --conf "spark.memory.storageFraction=0.5" --conf "spark.default.parallelism=2000" --conf "spark.sql.shuffle.partitions=10" --conf "spark.network.timeout=2400s" --conf "spark.shuffle.io.retryWait=600s" --conf "spark.rpc.askTimeout=5400s" --conf "hive.exec.dynamic.partition.mode=nonstrict" spark_test.py`

Spark engine created **24 tasks** for reading and processing the data and **10 tasks** for writing the data into the target table. Here I can see that the numbers of writing tasks are reduced from default **200 to 10**. Thus the time is **very much reduced**.

Totally spark took **2m 10s**. It is **75%** decreased from default execution time.

## Scenario - 7
### Dataset used: 57M	

In this scenario, I will create the target and source table as bucketed table. Let us check the performance of the spark after using bucketed table with dataset of 100k.

In this scenario I will run the spark-submit with the further reduced executer and driver configuration and other several performance improving properties mentioned in various blogs and changing the **spark.sql.shuffle.partitions=10.**

`queue peak_analytics`<br>
`executor-memory 8g`<br>
`executor-cores 16`<br>
`driver-memory 8g`<br>
`driver-cores 16`<br>
`conf "spark.sql.cbo.enabled=true"`<br>
`conf "spark.scaas.log.level=job"`<br>
`conf "spark.yarn.maxAppAttempts=2"`<br>
`conf "spark.executor.heartbeatInterval=30s"`<br>
`conf "spark.dynamicAllocation.executorIdleTimeout=180"`<br>
`conf "spark.dynamicAllocation.initialExecutors=50"`<br>
`conf "spark.dynamicAllocation.minExecutors=50"`<br>
`conf "spark.dynamicAllocation.maxExecutors=300"`<br>
`conf "spark.speculation=true"`<br>
`conf "spark.speculation.interval=100ms"`<br>
`conf "spark.speculation.multiplier=1.5"`<br>
`conf "spark.speculation.quantile=0.75"`<br>
`conf "spark.sql.broadcastTimeout=48000"`<br>
`conf "spark.yarn.max.executor.failures=100"`<br>
`conf "spark.yarn.am.memoryOverhead=5120"`<br>
`conf "spark.driver.maxResultSize=10g"`<br>
`conf "spark.memory.fraction=0.6"`<br>
`conf "spark.memory.storageFraction=0.5"`<br>
`conf "spark.default.parallelism=2000"`<br>
`conf "spark.sql.shuffle.partitions=10"`<br>
`conf "spark.network.timeout=2400s"`<br>
`conf "spark.shuffle.io.retryWait=600s"`<br>
`conf "spark.rpc.askTimeout=5400s"`<br>

I will create a python script which will contain the process of removing duplicates and moving data from source table to target table. I submitted the query using the command

`spark-submit --queue peak_analytics --executor-memory 8g --executor-cores 16 --driver-memory 8g --driver-cores 16  --conf "spark.sql.cbo.enabled=true" --conf "spark.scaas.log.level=job" --conf "spark.yarn.maxAppAttempts=2" --conf "spark.executor.heartbeatInterval=30s"  --conf "spark.dynamicAllocation.executorIdleTimeout=180" --conf "spark.dynamicAllocation.initialExecutors=50" --conf "spark.dynamicAllocation.minExecutors=50" --conf "spark.dynamicAllocation.maxExecutors=300" --conf "spark.speculation=true" --conf "spark.speculation.interval=100ms" --conf "spark.speculation.multiplier=1.5" --conf "spark.speculation.quantile=0.75" --conf "spark.sql.broadcastTimeout=48000" --conf "spark.yarn.max.executor.failures=100" --conf "spark.yarn.am.memoryOverhead=5120" --conf "spark.driver.maxResultSize=10g" --conf "spark.memory.fraction=0.6" --conf "spark.memory.storageFraction=0.5" --conf "spark.default.parallelism=2000" --conf "spark.sql.shuffle.partitions=10" --conf "spark.network.timeout=2400s" --conf "spark.shuffle.io.retryWait=600s" --conf "spark.rpc.askTimeout=5400s" --conf "hive.exec.dynamic.partition.mode=nonstrict" spark_test.py`

when I run the command I will get the following error:<br>
`-------------`<br>
`Error occured`<br>
`-------------`<br>
`Traceback (most recent call last):`<br>
`Hive bucketed table cannot be populated`<br>

For fixing the error add the following conf and then run again:

`spark.conf.set("hive.enforce.bucketing","false")`<br>
`spark.conf.set("hive.enforce.sorting","false")`<br>

Spark engine created **24 tasks** for reading and processing the data and **10 tasks** for writing the data into the target table.

Totally spark took **2m 14s**.It is **75% decreased** from default execution time.


## Scenario - 8
### Dataset used: 57M	

In this scenario, I will create the target and source table as bucketed table. Let us check the performance of the spark after using bucketed table with source dataset of 100k.In this scenario I will run the spark-submit with the default configuration.

I will create a python script which will contain the process of removing duplicates and moving data from source table to target table. I submitted the query using the command<br>

`spark-submit spark_test.py`

when I run the command I will get the following error:<br>
`-------------`<br>
`Error occured`<br>
`-------------`<br>
`Traceback (most recent call last):`<br>
`Hive bucketed table cannot be populated`<br>

For fixing the error add the following conf and then run again:

`spark.conf.set("hive.enforce.bucketing","false")`<br>
`spark.conf.set("hive.enforce.sorting","false")`<br>

Spark engine created **24 tasks** for reading and processing the data and **200 tasks** for writing the data into the target table.

Totally spark took **7m 20s**.It is **23% increase** from default execution time.

## Scenario - 9
### Dataset used: 57M	

In this scenario, I will create the target and source table as bucketed table. Let us check the performance of the spark when persist the storage level to “MEMORY_ONLY”. By default the storage level is “MEMORY_AND_DISK”.In this scenario I will run the spark-submit with the default configuration.

I will create a python script which will contain the process of removing duplicates and moving data from source table to target table. I submitted the query using the command

`spark-submit spark_test.py`

I will persist the dataframe using the following pyspark code<br>
`df.persist(pyspark.StorageLevel.MEMORY_ONLY)`

Spark engine created **24 tasks** for reading and processing the data and `200 tasks` for writing the data into the target table.

Totally spark took **7m 15s**.It is **25% increase** from default execution time.

## Conclusion:

From the above scenarios, I found that there is a performance improved when I changed the **spark.sql.shuffle.partitions=xx**. xx need to be altered on the **query, size of data ,joins and writes to the disk**. When the number of tasks changed from default 200 to 10, It only **took ¼th of the time** to complete the Process. Bucketing and non-bucketing shows produced the same result for our configurations.

