**GRAFT: A Distributed Debugger and Testing Tool for Apache Giraph**

On this page you can find information about the following:

* [Overview](#overview)
* [Debugging with Graft](#debugging-with-graft)
* [Testing with Graft](#testing-with-graft)
* [Limitations](#limitations)
* [Feature List](#feature-list)

Other pages of this wiki covers the following topics:
* [[How to debug with Graft]]
* [[Command line interface]]
* [[Graft GUI]] (Screenshots)
* [[Other Examples]] (the 3 recommended ways)
* [[Architecture of Graft]]

# Overview
Graft is debugging and testing tool for programs written for [Apache Giraph](https://giraph.apache.org/). In particular Graft helps users find bugs in their [Computation.compute()]() and [Master.compute()]() methods that result in a wrong computation being made on the graph, such as vertices sending wrong messages, or being assigned wrong vertex values, or updating aggregators in a wrong way. It is not designed to help users identify performance bottlenecks in Giraph or their programs. For an overview of Apache Giraph, please see [Giraph documentation](https://giraph.apache.org/intro.html) and the original [Pregel paper](http://kowshik.github.io/JPregel/pregel_paper.pdf).

Two of the common debugging cycles that Giraph programs go through are the following:

1. In the initial development cycle, the programmer first writes a Computation.compute() and optionally a Master.compute() method. Then he constructs a very small graph, say several vertices and edges, inside a text file and runs Giraph locally using the constructed small graph. The programmer puts println statements inside the compute() methods to dump one or more of: 1) messages being sent; 2) vertex values that are being set; 3) aggregator values that are being updated. Finally, the programmer inspects the log file of the local Hadoop worker to look at the dumped information and try to catch either a wrong-looking message, vertex value, or aggregator value. 

2. In later stages of the development cycle, the programmer is likely to encounter bugs that only appear on large graphs. Typically, the programmer launches a job in a distributed cluster and he may notice a bug either if there is an exception that's thrown, e.g. a NullPointerException or an IllegalArgumentException caused by a division by 0, or he may write a script or run an extra hadoop job to do a sanity check on the output vertex values and the sanity check fails, e.g. he notices that unlike what he expects, not all vertex values are positive and/or the vertex value of a particular vertex is not 0. In either case, the programmer then finds the ID of a single problematic vertex _v_ that either throws an exception or does not seem to have a correct value. Then he puts println statements in his code, this time only for _v_ and tries to understand what were the messages for _v_, what was the previous value of _v_, what were the aggregators when _v_ threw an exception or set its value in a wrong way.

Graft is  simplifies
   


  * Mention DebugConfig and that users can use custom DebugConfigs to capture message violations and vertex value violations and/or to pick which vertices to debug in a more sophisticated way than simply specifying its ID. 

# Debugging with Graft
Recommended Ways of Using Graft
   1. small graphs, debug all vertices, and then use Graft GUI to visually see how the vertex values are changing, inspect messages being sent, watch aggregators. Early in the development cycle.
   2. large graphs, running on a cluster to catch wrong messages or vertex values. When running on a large cluster and some values 
   3. large graphs, running on the cluster to catch an exception

# Testing with Graft
   * End-to-End Tests
   * Note about Unit tests

# Limitations
   * If vertices use any state that is not stored in aggregators, or vertex values, we cannot capture it. E.g. a static field used by vertices.
   * Topology Changes

# Feature List
   * Master.compute()
   * A very simple command line interface to list captured scenario, generateTestCases for replicating captured scenarios and debugging, and launch Graft GUI.