Graft's GUI is designed to help users visualize debugged Giraph jobs and generate their own graphs in an easy-to-use interactive manner. This page explains the various aspects of the GUI:

* [Overview](#overview)
* [Offline testing in Edit Mode](#offline-testing-in-edit-mode)
* [Debugging a basic Giraph program in Debug Mode](#debugging-a-basic-giraph-program-in-debug-mode)
* [Debugging a Giraph program with integrity violations](#debugging-a-giraph-program-with-integrity-violations)
* [Capturing Scenarios for step-by-step debugging](#capturing-scenarios-for-step-by-step-debugging) 

## Overview
Graft's GUI has two modes - **Debug Mode**, which is used to visualize debugged Giraph jobs and is explained subsequently, and, **Edit Mode**, which is used to generate custom graphs interactively. By default, the GUI opens in the Edit mode. 

Note that the following sections of this page assume that the debugger server is running on port 8000 on localhost. The debugger server can be run through the following command from the root of Graft's source tree -   
```
$ ./giraph-debug gui
giraph-debug: Starting Debugger GUI at http://localhost:8000/
```

## Offline testing in Edit Mode
Edit mode, as mentioned previously, allows users to create their own graphs. The most popular application of this mode is to generate test graphs to validate Giraph programs. The important components of the Edit mode are marked in the figure below - 

![Edit Mode](https://raw.githubusercontent.com/semihsalihoglu/graft/gh-pages/images/edit_mode.png)

**Graph Canvas**  
This is the main drawing area that allows users to add/delete nodes and edges to a graph. The following controls may be used to draw the graph - 
* Click in the open space to add a node, drag from one node to another to add an edge. 
* Ctrl-drag a node to move the graph layout. 
* Click a node or an edge to select it.
* Double-click a node to open the node editor (see below for details).
* Click on a node and start dragging to create an edge. 

The various components of the drawn graph are shown below - 

![Graph Components](https://raw.githubusercontent.com/semihsalihoglu/graft/gh-pages/images/graph_canvas.png)

The node editor is a pop-up that shows node attributes, edge values and outgoing/incoming messages. Double click a node to show the node editor.  

![Node Editor](https://raw.githubusercontent.com/semihsalihoglu/graft/gh-pages/images/node_editor.png)  

Once attributes are added to a node, or edge values are added to an edge through the node editor, the graph canvas is immediately refreshed to show the new information. 

**Generate Sample Graph**  
**Generate sample graph** controls provide a set of commonly used sample graphs. The user may choose from one of the existing sample graph presets in the drop-down, fill-up the graph's parameters and click "Generate" to see the sample graph on the Graph Canvas. 

**Generate Test Graph**  
**Generate Test Graph** generates the JAVA code for the graph in the canvas area in the Giraph input format. The code is asynchronously fetched from the debugger server and displayed on the same page below in the "Test code" area from which it can be copied to the clipboard or downloaded as a .java file. 

## Debug a basic Giraph program in Debug Mode
To debug a Giraph program, the user must enter the Job ID of the Hadoop job spawned by the Giraph program in the "Fetch Job Input" box (see "Edit Mode" screenshot above). The Graph Canvas is updated with the graph structure from the user's Giraph program. Note that only the debugged vertices (as specified in the Debug Config) are shown in the GUI. The Debug Mode has two views - **Graph View**, that shows the node-link structure of the graph, and **Table View**, that shows the same information in a tabular format. Graph View is opened by default for reasonably small graphs. However, for large graphs, only table view is supported. The Graph View for a typical small graph is shown below

![Debug Mode](https://raw.githubusercontent.com/semihsalihoglu/graft/gh-pages/images/debug_basic.png)  

The important points to note about the above screenshot are - 
* Vertices not debugged in this superstep are semi-transparent. 
* Superstep controls allow the user to move one step backward/forward from the current superstep. The graph canvas (or table view) is updated accordingly. 
* The view can be toggled by the user. However, showing very large graphs in an SVG is computationally prohibitive. Therefore, for large graphs, the Graph View will be empty and only Table view is useful.  

## Debugging a Giraph program with integrity violations
Graft allows users to specify message and vertex integrity violations. Vertices that violate these constraints, or throw exceptions are captured by Graft and shown on the left panel (**Validation Panel**) alongside the graph canvas. If at least one vertex violates a constraint or throws an exception, the validation panel shows the corresponding label in a red color. A green label signifies no vertex caused a violation of that type, while a light gray label implies an error in fetching the violation details. For instance, the following job violates vertex integrity constraints while no vertex throws an exception or violates message integrity constraints.

![Validation Panel](https://raw.githubusercontent.com/semihsalihoglu/graft/gh-pages/images/valpanel_compact.png)
  -> Hover over the panel to see the full labels ->![Validation Panel](https://raw.githubusercontent.com/semihsalihoglu/graft/gh-pages/images/valpanel_preview.png)  

Click on the erring label to see the violation details. The following screenshot shows the vertex integrity violation details alongside table view.
 
![Validation Panel](https://raw.githubusercontent.com/semihsalihoglu/graft/gh-pages/images/valpanel_expand.png)

## Capturing Scenarios for step-by-step debugging.
Graft allows users to capture the scenarios in which a particular bug can be reproduced. The scenarios that may be captured are -
* Vertex Scenario - Replicates the Computation class context of a particular vertex at a particular superstep. 
* Master Scenario - Replicates the MasterCompute context of a particular superstep. 

Clicking on "Capture Scenario" from anywhere on the GUI fetches a compilable JAVA program from the debugger server. The code is displayed in the "Test Code" area below the graph canvas on the same page. This program is a JUnit test case which first reproduces the captured context and then calls the appropriate _compute() method. The user can drag or copy and paste this test case to an IDE and using the IDE's debugger, step into the code to debug his compute(). 

