On this page we give some other examples of how Graft can help Giraph programmers find bugs in their programs.

Let's first load some graphs into HDFS
```bash
wget http://infolab.stanford.edu/gps/sample-data/soc-Epinions1-u-n.txt
hadoop fs -put soc-Epinions1-u-n.txt /
```

### Regular Debugging
In this example, we use the BuggyConnectedComponentsComputation class, which intentionally plants a dummy bug into org.apache.giraph.examples.ConnectedComponentsComputation algorithm. At the end of this algorithm, the value of each vertex v equals to the ID of the component v belongs to. In the original algorithm, the ID of each component is equal to the minimum vertex ID in the component. For sake of demonstration, we change a < to > in the code, and now the ID of each component is the maximum vertex ID in the component. Note that this still finds the components correctly, yet we assume that the programmer is expecting small component ID values for the sake of demonstration. 

The simplest way to start debugging BuggyConnectedComponentsComputation is to run the giraph-debug without any additional parameter. In its default mode giraph-debug will make Graft debug a few vertices from each worker, which we can then visualize by going to the Graft GUI.

```bash
giraph-debug  \
    target/giraph-debugger-1.1.0-SNAPSHOT-for-hadoop-1.2.1-jar-with-dependencies.jar org.apache.giraph.GiraphRunner \
    org.apache.giraph.debugger.examples.integrity.BuggyConnectedComponentsComputation \
    -vif org.apache.giraph.io.formats.IntIntNullTextInputFormat \
    -vip /soc-Epinions1-u-n.txt \
    -vof org.apache.giraph.io.formats.IdWithValueTextOutputFormat \
    -op connected_components_regular.$RANDOM \
    -w 1 \
    -ca giraph.SplitMasterWorker=false \
    #
```

Now save the job Id that Hadoop will print. Now run:

```bash
giraph-debug gui
```

And point your browser to the link http://{your-host}:8000. And give the Graph jobId in the UI to inspect the vertices that are debugged. You can move forward and backward in the computation by clicking next/previous superstep buttons. This is one of the ways the programmer can catch that the vertex values are increasing other than decreasing.

### Vertex Value Constraints

```bash
giraph-debug \
  org.apache.giraph.debugger.examples.integrity.ConnectedComponentsVValueIntegrityDebugConfig \
  target/giraph-debugger-1.1.0-SNAPSHOT-for-hadoop-1.2.1-jar-with-dependencies.jar  org.apache.giraph.GiraphRunner  \
  org.apache.giraph.debugger.examples.integrity.BuggyConnectedComponentsComputation \
  -vif org.apache.giraph.io.formats.IntIntNullTextInputFormat  \
  -vip /soc-Epinions1-u-n.txt  \
  -vof org.apache.giraph.io.formats.IdWithValueTextOutputFormat \
  -op connected_components_regular.$RANDOM \
  -w 1 \
  -ca giraph.SplitMasterWorker=false
```
### Message Value Constraints

```bash
giraph-debug \
  org.apache.giraph.debugger.examples.integrity.ConnectedComponentsMsgIntegrityDebugConfig \
  target/giraph-debugger-1.1.0-SNAPSHOT-for-hadoop-1.2.1-jar-with-dependencies.jar  org.apache.giraph.GiraphRunner  \
  org.apache.giraph.debugger.examples.integrity.BuggyConnectedComponentsComputation \
  -vif org.apache.giraph.io.formats.IntIntNullTextInputFormat  \
  -vip /soc-Epinions1-u-n.txt  \
  -vof org.apache.giraph.io.formats.IdWithValueTextOutputFormat \
  -op connected_components_regular.$RANDOM \
  -w 1 \
  -ca giraph.SplitMasterWorker=false
```

### Catching Exceptions


### Combining Integrity Constraint and Regular Traces:

Along with capturing message violation constraints, you can also choose to capture regular traces for some vertices and/or their neighbors, by using Graft's command line interfaces options, such as -V, and -N. For a full list of Graft's command line interface options, please see our wiki on [[Graft's Command line interface|Command line interface]]. 

```bash
giraph-debug -V 100 -V 120 -N \
  org.apache.giraph.debugger.examples.integrity.ConnectedComponentsMsgIntegrityDebugConfig \
  target/giraph-debugger-1.1.0-SNAPSHOT-for-hadoop-1.2.1-jar-with-dependencies.jar  org.apache.giraph.GiraphRunner  \
  org.apache.giraph.debugger.examples.integrity.BuggyConnectedComponentsComputation \
  -vif org.apache.giraph.io.formats.IntIntNullTextInputFormat  \
  -vip /soc-Epinions1-u-n.txt  \
  -vof org.apache.giraph.io.formats.IdWithValueTextOutputFormat \
  -op connected_components_regular.$RANDOM \
  -w 1 \
  -ca giraph.SplitMasterWorker=false
```

And you can also have full control over what to capture by overriding each method of DebugConfig in your own debug config class, such as whether to catch exceptions, put message of integrity violation constraints, which vertices to debug, and others. For a full list of what can be configured in a custom DebugConfig, please see [[DebugConfig.java|https://github.com/semihsalihoglu/graft/blob/master/src/main/java/org/apache/giraph/debugger/DebugConfig.java]].  
