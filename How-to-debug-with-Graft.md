# How to Debug with Graft
Graft can launch typical Giraph jobs in debugging mode, with little code change by the user.  Especially when Giraph jobs are launched using the [GiraphRunner](https://giraph.apache.org/apidocs/org/apache/giraph/GiraphRunner.html), Graft provides a simple way to switch them to debugging mode.  It automatically instruments the user's Computation class as well as the MasterCompute class, and injects necessary classes for capturing traces to the temporary jar submitted for the job for debugging.

In this page, the following topics are described:

* [How to launch Giraph jobs for debugging using Graft](#launching-giraph-jobs-for-debugging)
* [What debugging options Graft provides](#options-for-advanced-debugging)
* [How to use a custom DebugConfig class](#using-custom-debugconfig)

Graft must be already installed as written in the [[How to Install|Installing Graft]] page.


## Launching Giraph Jobs for Debugging

### Basic Debugging
Graft can help debug Giraph jobs launched with the GiraphRunner class with nearly no change to the user's code.  Instead of running GiraphRunner through `hadoop jar` command, use the `giraph-debug` command, which is included at the top of Graft's source tree.
```bash
giraph-debug  $JAR_FILE  org.apache.giraph.GiraphRunner  ...
```

For example, if a normal Giraph job is launched as follows:
```bash
hadoop jar \
    target/giraph-examples-*.jar  org.apache.giraph.GiraphRunner \
    org.apache.giraph.examples.SimpleShortestPathsComputation \
    -vif org.apache.giraph.io.formats.JsonLongDoubleFloatDoubleVertexInputFormat \
    -vip shortestPathsInputGraph \
    -vof org.apache.giraph.io.formats.IdWithValueTextOutputFormat \
    -op shortestPathsOutputGraph.$RANDOM \
    -w 1 \
    -ca giraph.SplitMasterWorker=false \
    #
```

By substituting the first two words, i.e., `hadoop jar`, with `giraph-debug`, it can be launched in debugging mode with Graft:
```bash
giraph-debug \
    target/giraph-examples-*.jar  org.apache.giraph.GiraphRunner \
    org.apache.giraph.examples.SimpleShortestPathsComputation \
    # ... rest are the same as above
```

Find and copy the job identifier from the output, e.g., `job_201405221715_0005`, to later access what's been captured through Graft's [[command-line interface]] or [[graphical user interface|Graft GUI]].


## Options for Advanced Debugging

### Capturing Certain Supersteps
It is possible to tell Graft which supersteps to debug by passing the numbers over the `-S` option:
```bash
giraph-debug  -S $SUPERSTEP_NO  $JAR_FILE  org.apache.giraph.GiraphRunner  ...
```
By default, Graft will debug all supersteps.

For example, if only the first three supersteps were to be captured, their numbers could be specified as the following:
```bash
giraph-debug -S 0 -S 1 -S 2 \
    target/giraph-examples-*.jar  org.apache.giraph.GiraphRunner \
    org.apache.giraph.examples.SimpleShortestPathsComputation \
    # ...
```


### Capturing Certain Vertices
It is also possible to tell Graft which vertices to debug by passing their vertex IDs over the `-V` option:
```bash
giraph-debug  -V $VERTEX_ID  $JAR_FILE  org.apache.giraph.GiraphRunner  ...
```
By default, Graft will debug all vertices, unless a custom DebugConfig class is specified.

For example, if only the first few odd numbered vertices were to be captured, their IDs could be specified as the following:
```bash
giraph-debug -V{1,3,5,7,9} \
    target/giraph-examples-*.jar org.apache.giraph.GiraphRunner \
    org.apache.giraph.examples.SimpleShortestPathsComputation \
    # ...
```

### Debugging Neighbors
In order to also capture the neighbors of the vertices of interest, `-N` option can be turned on:
```bash
giraph-debug  -V $VERTEX_ID  -N  $JAR_FILE  org.apache.giraph.GiraphRunner  ...
```
Caveat: Only the "incoming" neighbors that have an edge pointing to the vertices specified by `-V` options will be captured.


### Debugging MasterCompute
Graft detects which MasterCompute class is used for the job (by searching the `-mc` option) and captures its traces as well.
```bash
giraph-debug  $JAR_FILE  org.apache.giraph.GiraphRunner  ...  -mc $MASTERCOMPUTE_CLASS ...
```

By default, Graft analyzes the MasterCompute class and tries to detect whether it switches to different Computation classes other than the one passed directly to GiraphRunner.  It instruments all the Computation classes found to be referenced from the MasterCompute class, so that their traces can also be captured.  In order to limit the Computation classes of interest, their names can be passed over the `-C` option.
```bash
giraph-debug  -C $COMPUTATION_CLASS  $JAR_FILE  org.apache.giraph.GiraphRunner  ...  -mc $MASTERCOMPUTE_CLASS ...
```

## Using Custom DebugConfig
If none of the above options are sufficient, a [[custom DebugConfig class can be used to programmatically control the debugging|Advanced Examples]].  The name of the DebugConfig class can be passed after any options, before the jar file:
```bash
giraph-debug  ...  $DEBUGCONFIG_CLASS  $JAR_FILE  org.apache.giraph.GiraphRunner  ...
```

For example, an example DebugConfig included in Graft can be specified as the following:
```bash
giraph-debug  -V{1,5,10}  org.apache.giraph.debugger.examples.simpledebug.SimpleShortestPathsDebugConfig \
    target/giraph-examples-*.jar org.apache.giraph.GiraphRunner \
    org.apache.giraph.examples.SimpleShortestPathsComputation \
    # ...
```
