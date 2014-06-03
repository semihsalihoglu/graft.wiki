Graft's GUI is designed to help users visualize debugged Giraph jobs and generate their own graphs in an easy-to-use interactive manner. This page explains the various aspects of the GUI:

* [Overview](#overview)
* Offline testing in Edit Mode
* Debugging a basic Giraph Job in Debug Mode
* Debugging a Giraph job with integrity violations
* Capturing Scenarios 

## Overview
Graft's GUI has two modes - **Debug Mode**, which is used to visualize debugged Giraph jobs and is explained subsequently, and, **Edit Mode**, which is used to generate custom graphs interactively. By default, the GUI opens in the Edit mode. 

Note that the following sections of this page assume that the debugger server is running on port 8000 on localhost. The debugger server can be run through the following command from the root of Graft's source tree -   
```
$ ./giraph-debug gui
giraph-debug: Starting Debugger GUI at http://localhost:8000/
```

* Offline testing in Edit Mode
Edit mode, as mentioned previously, allows users to create their own graphs. The most popular application of this mode is to generate test graphs to validate Giraph programs. The important components of the Edit mode are marked in the figure below - 

![Edit Mode](https://raw.githubusercontent.com/vikeshkhanna/graft/gh-pages/images/edit_mode.png)

**Graph Canvas**  
This is the main drawing area that allows users to add/delete nodes and edges to a graph. The following controls may be used to draw the graph - 
* Click in the open space to add a node, drag from one node to another to add an edge. 
* Ctrl-drag a node to move the graph layout. 
* Click a node or an edge to select it.
* Double-click a node to open the node editor.
* Click on a node and start dragging to create an edge. 

**Generate Sample Graph**  
**Generate sample graph** controls provide a set of commonly used sample graphs. The user may choose from one of the existing sample graph presets in the drop-down, fill-up the graph's parameters and click "Generate" to see the sample graph on the Graph Canvas. 

**Generate Test Graph**  
**Generate Test Graph** generates the JAVA code for the graph in the canvas area in the Giraph input format.   