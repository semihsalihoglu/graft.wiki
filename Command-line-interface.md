# Graft's Command Line Interface
Most of Graft's basic functionality is available through its command-line interface.  In addition to [[launching a Giraph job for debugging|How to debug with Graft]], the command-line interface provides the following modes:

* [Listing the captured job IDs](#listing-all-captured-job-ids)
* [Listing the supersteps and vertices whose traces have been captured for a job](#listing-traces-captured-for-a-job)
* [Viewing an individual trace](#viewing-a-captured-trace)
* [Generating JUnit test code for a Computation class replicating the context of a vertex at a particular superstep](#generating-junit-test-for-computation)
* [Generating JUnit test code for the MasterCompute class replicating the context at a particular superstep](#generating-junit-test-for-mastercompute)

It is possible to configure where Graft reads and writes things by [setting some environment variables](#configurable-environment-variables).

## Listing All Captured Job IDs

```bash
giraph-debug list
```

For example, a typical output will look like:
```
$ giraph-debug list
list  job_201405262356_0001
list  job_201405262356_0002
list  job_201405262356_0003
list  job_201405262356_0004
list  job_201405262356_0005
list  job_201405262356_0006
list  job_201405262356_0007
list  job_201405271720_0001
list  job_201405271720_0008
list  job_201405271720_0009
list  job_201405271720_0010
list  job_201405271720_0011
list  job_201405271720_0012
list  job_201405271720_0013
list  job_201405271720_0014
list  job_201405271720_0015
list  job_201405271720_0016
```

## Listing Traces Captured for a Job

```bash
giraph-debug list  $JOB_ID
```

For example, a typical usage will look like:
```
$ giraph-debug list  job_201405271720_0016
mktest-master    job_201405271720_0016     0  TestMaster_job_201405271720_0016_S0
mktest-master    job_201405271720_0016     0  TestMaster_job_201405271720_0016_S0
mktest-master    job_201405271720_0016     0  TestMaster_job_201405271720_0016_S0
mktest-master    job_201405271720_0016     0  TestMaster_job_201405271720_0016_S0
mktest-master    job_201405271720_0016    15  TestMaster_job_201405271720_0016_S15
mktest-master    job_201405271720_0016     3  TestMaster_job_201405271720_0016_S3
mktest-master    job_201405271720_0016     6  TestMaster_job_201405271720_0016_S6
mktest-master    job_201405271720_0016     9  TestMaster_job_201405271720_0016_S9
dump             job_201405271720_0016     0        1
dump             job_201405271720_0016     0       10
dump             job_201405271720_0016     0        4
dump             job_201405271720_0016     0        7
dump             job_201405271720_0016     0        1
dump             job_201405271720_0016     0       10
dump             job_201405271720_0016     0        4
dump             job_201405271720_0016     0        7
dump             job_201405271720_0016     0        1
dump             job_201405271720_0016     0       10
dump             job_201405271720_0016     0        4
dump             job_201405271720_0016     0        7
dump             job_201405271720_0016     0        1
dump             job_201405271720_0016     0       10
dump             job_201405271720_0016     0        4
dump             job_201405271720_0016     0        7
dump             job_201405271720_0016    15        1
dump             job_201405271720_0016     3        4
dump             job_201405271720_0016     6        7
dump             job_201405271720_0016     9       10
mktest           job_201405271720_0016     0        1  Test_job_201405271720_0016_S0_V1
mktest           job_201405271720_0016     0       10  Test_job_201405271720_0016_S0_V10
mktest           job_201405271720_0016     0        4  Test_job_201405271720_0016_S0_V4
mktest           job_201405271720_0016     0        7  Test_job_201405271720_0016_S0_V7
mktest           job_201405271720_0016     0        1  Test_job_201405271720_0016_S0_V1
mktest           job_201405271720_0016     0       10  Test_job_201405271720_0016_S0_V10
mktest           job_201405271720_0016     0        4  Test_job_201405271720_0016_S0_V4
mktest           job_201405271720_0016     0        7  Test_job_201405271720_0016_S0_V7
mktest           job_201405271720_0016     0        1  Test_job_201405271720_0016_S0_V1
mktest           job_201405271720_0016     0       10  Test_job_201405271720_0016_S0_V10
mktest           job_201405271720_0016     0        4  Test_job_201405271720_0016_S0_V4
mktest           job_201405271720_0016     0        7  Test_job_201405271720_0016_S0_V7
mktest           job_201405271720_0016     0        1  Test_job_201405271720_0016_S0_V1
mktest           job_201405271720_0016     0       10  Test_job_201405271720_0016_S0_V10
mktest           job_201405271720_0016     0        4  Test_job_201405271720_0016_S0_V4
mktest           job_201405271720_0016     0        7  Test_job_201405271720_0016_S0_V7
mktest           job_201405271720_0016    15        1  Test_job_201405271720_0016_S15_V1
mktest           job_201405271720_0016     3        4  Test_job_201405271720_0016_S3_V4
mktest           job_201405271720_0016     6        7  Test_job_201405271720_0016_S6_V7
mktest           job_201405271720_0016     9       10  Test_job_201405271720_0016_S9_V10
```

## Viewing a Captured Trace

```bash
giraph-debug dump  $JOB_ID  $SUPERSTEP_NO  $VERTEX_ID
```

For example, a typical usage will look like:
```
$ giraph-debug dump  job_201405271720_0016  9  10
org.apache.giraph.debugger.utils.GiraphVertexScenarioWrapper@52ab94fd

vertexIdClass: org.apache.hadoop.io.LongWritable
classUnderTest: org.apache.giraph.examples.SimpleShortestPathsComputation
vertexValueClass: org.apache.hadoop.io.DoubleWritable
incomingMessageClass: org.apache.hadoop.io.DoubleWritable
outgoingMessageClass: org.apache.hadoop.io.DoubleWritable

config: Configuration: core-default.xml, core-site.xml, mapred-default.xml, mapred-site.xml, hdfs-default.xml, hdfs-site.xmlsuperstepNo: 9
totalNumVertices: 15
totalNumEdges: 15
numAggregators: 0
vertexId: 10
vertexValueBefore: 1.7976931348623157E308
vertexValueAfter: 4500.0
numNeighbors: 1
neighbor: nbrId: 11 edgeValue: 1000.0
incoming message: 4500.0
numOutgoingMessages: 1
outgoingMessage: destinationId: 11 message: 5500.0
hasExceptionWrapper: false
```

## Generating JUnit Test for Computation

```bash
giraph-debug mktest  $JOB_ID  $SUPERSTEP_NO  $VERTEX_ID  $TEST_NAME
```

For example, a typical usage will look like:
```
$ giraph-debug mktest  job_201405271720_0016  9  10  Test_job_201405271720_0016_S9_V10
Wrote Test_job_201405271720_0016_S9_V10.java
```


## Generating JUnit Test for MasterCompute

```bash
giraph-debug mktest-master  $JOB_ID  $SUPERSTEP_NO  $TEST_NAME
```

For example, a typical usage will look like:
```
$ giraph-debug mktest-master  job_201405271720_0016  9  TestMaster_job_201405271720_0016_S9
Wrote TestMaster_job_201405271720_0016_S9.java
```


## Configurable Environment Variables
* `TRACE_ROOT` decides where to store the traces at HDFS.  By default they are stored under `/giraph-debug-traces/$JOB_ID/` where `$JOB_ID` is the job's ID.
* `JARCACHE_HDFS` decides where to keep around the job jars for debugging at HDFS.  By default they are stored under `$TRACE_ROOT/jars/`.
* `JARCACHE_LOCAL` decides where to keep the job jars for debugging locally.  By default they are stored under `~/.giraph-debugger/jars/`.