**GRAFT: A Distributed Debugger and Testing Tool for Apache Giraph**

[[introduction to foo|FooIntro]]

On this page you can find the following information:
Overview
Debugging with Graph
  * Mention DebugConfig and that users can use custom DebugConfigs to capture message violations and vertex value violations and/or to pick which vertices to debug in a more sophisticated way than simply specifying its ID. 
Recommended Ways of Using Graft
   1. small graphs, debug all vertices, and then use Graft GUI to visually see how the vertex values are changing, inspect messages being sent, watch aggregators. Early in the development cycle.
   2. large graphs, running on a cluster to catch wrong messages or vertex values. When running on a large cluster and some values 
   3. large graphs, running on the cluster to catch an exception
Testing with Graft
   * 
Limitations & Future Work
Other Features

The rest of this wiki contains information about the following topics:
* How to debug with Graft
* Command line interface
* GUI (Screenshots)
* Other Examples (the 3 recommended ways)
* Architecture of Graft