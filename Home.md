**GRAFT: A Distributed Debugger and Testing Tool for Apache Giraph**

On this page you can find information about the following:

* [Overview](#overview)
* [Motivation for Graft's Approach](#motivation-for-grafts-approach)
* [Limitations](#limitations)
* [Feature List](#feature-list)

Other pages of this wiki covers the following topics:
* [[How to debug with Graft]]
* [[Command line interface]]
* [[Graft GUI]] (Screenshots)
* [[Other Examples]] (the 3 recommended ways)
* [[Architecture of Graft]]

# Overview
Graft is a debugging and testing tool for programs written for [Apache Giraph](https://giraph.apache.org/). In particular Graft helps users find bugs in their [_Computation.compute()_](http://giraph.apache.org/apidocs/org/apache/giraph/graph/Computation.html) and [_Master.compute()_](https://giraph.apache.org/giraph-core/apidocs/org/apache/giraph/master/MasterCompute.html) methods that result in an incorrect computation being made on the graph, such as incorrect messages being sent between vertices, vertices being assigned incorrect vertex values, or aggregators being updating in an incorrect way. Note that Graft is NOT designed to help users identify performance bottlenecks in Giraph or their programs. For an overview of Apache Giraph, please see [Giraph documentation](https://giraph.apache.org/intro.html) and the original [Pregel paper](http://kowshik.github.io/JPregel/pregel_paper.pdf). Below we describe how Graft helps users debug and test their Giraph jobs. For a motivation for Graft's approach to debugging and testing please [see](#motivation-for-grafts-approach).

***

**Debugging Giraph programs**: Graft's debugging functionality is based on the idea of **_capturing_** a very small number of (buggy looking) contexts under which users' _compute()_ methods executed, **_visualizing_** these captured contexts in an easy and intuitive fashion, and **_reproducing_** these contexts for the users in a compilable program to enable step-by-step debugging into the _compute()_ methods under these captured contexts. The compilable program is a junit test case, which contains code that reproduces the context and then calls the appropriate compute() method. For step-by-step debugging, users run their IDE's debugger (such as Eclipse's debugger) on the generated unit test. A context for _Computation.compute()_ consists of a previous vertex value, a set of incoming messages, and a set of aggregators. A context for Master.compute() consists of a set of aggregators. 

To this end, Graft has four core components:

1. [**DebugConfig.java**](https://github.com/semihsalihoglu/distributed_graph_debugger/blob/master/backend/src/main/java/stanford/infolab/debugger/instrumenter/DebugConfig.java): is a simple programmatic way of specifying when to capture a context in a Giraph job. Using _DebugConfig_, the user can specify the following: i) a set of vertices, for which the _Computation.compute()_ contexts will be captured; ii) a set of supersteps to capture contexts; iii) message value constraints to capture the contexts when an incorrect messages are being sent; iv) vertex value constraints to capture the contexts when incorrect values are assigned to vertices; and v) whether to capture contexts when a vertex throws an exception. If the program contains a _Master.compute()_, Graft always captures its context every superstep.

2. **Command Line Interface**: is the used to launch the Giraph jobs that users want to debug. When debug jobs are launched Graft first instruments user's _.compute()_ methods according to the _DebugConfig_ the user specifies. The command line interface also has simple shortcuts to use common debug configurations for users who do not need a custom _DebugConfig_. The instrumented code is then launched as a normal Giraph job. During the computation, the instrumented code captures one or more contexts that are specified in the _DebugConfig_.

3. **Graft GUI**: A simple an intuitive GUI to visualize the contexts that were captured during the debug run. Users can start visualizing the captured contexts from the first superstep and move forward and backward in supersteps. The GUI displays the captured vertices, the set of captured aggregators for different supersteps, message and vertex value constraints that were violated, and exceptions that were thrown during the computation. User's can can visualize the captured vertices in a node-link format, if there's a small number of them, or in a tabular view when a large number of vertex contexts are captured. 

4. Contexts Reproduction through Unit Tests:
   
***

**Testing Giraph programs**: Graft's GUI helps programmers easily construct small graphs which they can use for running end-to-end tests. It also helps generate code-snippets, from the constructed graphs, which programmers can copy and paste into their test suites.


  * Mention DebugConfig and that users can use custom DebugConfigs to capture message violations and vertex value violations and/or to pick which vertices to debug in a more sophisticated way than simply specifying its ID. 

# Debugging with Graft

Two of the common debugging cycles that Giraph programmers go through are the following:

1. In the early development cycle, the programmer first writes a _Computation.compute()_ and optionally a _Master.compute()_ method. Then he constructs a very small graph (say several vertices and edges) inside a text file and runs Giraph locally using this small graph as input. The programmer puts println statements inside the compute() methods to dump one or more of the following: 1) messages that are being sent; 2)  values that are being assigned to vertices; and 3) aggregator values that are being registered and updated. Finally, the programmer inspects the log file of the local Hadoop worker to look at the dumped information and try to catch either an incorrect-looking message, vertex value, or aggregator value. During this cycle, the programmer is catches some bugs that can be identified on small graphs.

2. In later stages of the development cycle, after fixing the bugs that appear on small graphs, the programmer encounters bugs that only appear on large graphs. Typically, the programmer launches a job in a distributed cluster and he may notice a bug either if there is an exception that's thrown, e.g. a NullPointerException or an IllegalArgumentException caused by a division by 0, or he may write a script or run an extra hadoop job to do a sanity check on the output vertex values and the sanity check fails, e.g. he notices that unlike what he expects, not all vertex values are positive and/or the vertex value of a particular vertex is not 0. In either case, the programmer then finds the ID of a single problematic vertex _v_ that either throws an exception or does not seem to have a correct value. He then puts println statements in his code, this time only for _v_ and tries to understand what were the messages for _v_, what was the previous value of _v_, what were the aggregators when _v_ threw an exception or set its value in a wrong way. Then with additional println statements and by inspecting the log file of the correct Hadoop worker, the programmer tries to identify the bug that caused _v_ to throw an exception or an incorrect value to be assigned to _v_.

Recommended Ways of Using Graft
   1. small graphs, debug all vertices, and then use Graft GUI to visually see how the vertex values are changing, inspect messages being sent, watch aggregators. Early in the development cycle.
   2. large graphs, running on a cluster to catch wrong messages or vertex values. When running on a large cluster and some values 
   3. large graphs, running on the cluster to catch an exception

# Testing with Graft
   * End-to-End Tests
   * Note about Unit tests

# Motivation for Graft's Approach

# Limitations
   * If vertices use any state that is not stored in aggregators, or vertex values, we cannot capture it. E.g. a static field used by vertices.
   * Topology Changes

# Feature List
   * Master.compute()
   * A very simple command line interface to list captured scenario, generateTestCases for replicating captured scenarios and debugging, and launch Graft GUI.