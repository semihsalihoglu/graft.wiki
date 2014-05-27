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
Graft is debugging and testing tool for programs written for [Apache Giraph](https://giraph.apache.org/). In particular Graft helps users find bugs in their [Computation.compute()](http://giraph.apache.org/apidocs/org/apache/giraph/graph/Computation.html#compute(org.apache.giraph.graph.Vertex,%20java.lang.Iterable)) and [MasterCompute.compute()](http://giraph.apache.org/apidocs/org/apache/giraph/master/MasterCompute.html#compute()) methods that result in a wrong computation being made on the graph, such as vertices sending wrong messages, or being assigned wrong vertex values, or updating aggregators in a wrong way. It is not designed to help users identify performance bottlenecks in Giraph or their programs. For an overview of Apache Giraph, please see [Giraph documentation](http://giraph.apache.org).

Two common ways programmers debug Giraph programs are the following: 1) Programmer constructs a very small graph, say several vertices and edges. Runs Giraph locally, puts println statements in the code to dump the messages being sent 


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