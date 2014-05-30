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
And point your browser to the link http://{your-host}:8000. And give the Graph jobId in the UI to inspect the vertices that are debugged. You can move forward and backward in the computation by clicking next/previous superstep buttons. This is one of the ways the programmer can catch that the vertex values are increasing instead of decreasing (the expected behavior in our running example).

### Vertex Value Constraints

Another way to catch our planted bug in BuggyConnectedComponentsComputation is to specify a vertex value constraint in a custom DebugConfig. The [[ConnectedComponentsVValueIntegrityDebugConfig|https://github.com/semihsalihoglu/graft/blob/master/src/main/java/org/apache/giraph/debugger/examples/integrity/ConnectedComponentsVValueIntegrityDebugConfig.java]] implements the _shouldCheckVertexValueIntegrity()_ and _isVertexValueCorrect(I vertexId, V value)_ methods.  _shouldCheckVertexValueIntegrity()_ simply return true, and  _isVertexValueCorrect(I vertexId, V value)_ verifies that the value of vertices are less than or equal to their IDs. We can run Graft with ConnectedComponentsVValueIntegrityDebugConfig as follows, and Graft will capture a some of the vertices that violate the the constraint specified in this debug config.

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
 
When you now go to Graft GUI with the jobId hadoop returns, you can see that starting from superstep 2, the V icon on the left will turn red. When you click on the V icon, you will see a capture button next to each vertex that violated our vertex value constraint and that Graft captured (Graft limits how many constraint violations it captures). By clicking on capture you can get the java unit test for that vertex do step-by-step debugging to reproduce how that vertex was assigned a value greater than its ID. You can notice that it was because the vertex received a message larger than it's ID, and picked the maximum instead of minimum, when it was picking which new value to assign to itself.

### Message Value Constraints
A third way to catch our planted bug is to specify a message value constraint in a custom DebugConfig. The [[ConnectedComponentsMsgIntegrityDebugConfig|https://github.com/semihsalihoglu/graft/blob/master/src/main/java/org/apache/giraph/debugger/examples/integrity/ConnectedComponentsMsgIntegrityDebugConfig.java]] implements the _shouldCheckMessageIntegrity()_ and _isMessageCorrect(I srcId, I dstId, M1 message)_ methods.  _shouldCheckMessageIntegrity()_ simply return true, and  _isMessageCorrect(I srcId, I dstId, M1 message)_ verifies that the message values sent are less than or equal to the IDs of the source vertices. We can run Graft with ConnectedComponentsMsgIntegrityDebugConfig as follows:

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

Similar to our vertex value constraint example, in the Graft GUI you can see that starting from superstep 2, the M icon on the left will turn red. When you click on the M icon, you will see a capture button next to (srcId, dstId, message) triples for each message that violated our constraint and that Graft captured (again Graft limits how many constraint violations it captures). By clicking on capture you can get the java unit test for the sender vertex of an incorrect message and do a step-by-step debugging to reproduce how that vertex was assigned a value greater than its ID (you can notice that it was because the vertex received a message larger than it's ID, assigned that value to its value incorrectly, and tried to send its value as a message to its neighbors.

### Catching Exceptions

Graft by default captures traces when a vertex throws an exception. You can reproduce the contexts for these traces by starting Graft's GUI with your jobId, and then go to the superstep in which the exception was thrown. You will see that the E icon on the left hand side will be red. When you click on it you will see a capture button next to each vertex that threw an exception. By clicking on capture you can get the java unit test for the vertex that threw an exception, and do step-by-step debugging to inspect the cause of the exception.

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
