This package give you the option to draw your graph ,  make the algorithms on your graph and see what changed after some of the algorithms.
For drawing the graph we use JFrame of java using JOptionPane ("https://alvinalexander.com/java/joptionpane-showinputdialog-examples").
When running the gui on your graph a window will show up with your graph.
The nodes of the graph are red , the edges and the weight of the edges are black.
On every edge we have a yellow point , this point show us the direction of the edge , the point is close to the destination of the edge. 
When activating the algorithms tsp and shortest path there will be a change on the graph . 
The edges color that contains in the answer of the algorithms will change to blue. 
There  are two main options on the bar : File , Algo.
In File bar you have the option to make the following algorithm on your graph: save , load , drawGraph , addNode , add edge , remove edge.
In Algo  bar you have the option to make the following algorithms : ShortestPath , ShortestPathDist , isConnected , TSP.

Examples of drawing a graph :

![bar1](https://user-images.githubusercontent.com/57350330/71583315-90647900-2b16-11ea-85f0-c1d3e1db0c6a.jpeg)


example of save to file:
![save](https://user-images.githubusercontent.com/57350330/71583431-1385cf00-2b17-11ea-8140-5916f65e696f.jpeg)

Example of load from file:
![load](https://user-images.githubusercontent.com/57350330/71583468-3ca65f80-2b17-11ea-916e-bae86c197809.jpeg)
Example for shortest path:
![shortest](https://user-images.githubusercontent.com/57350330/71583494-63fd2c80-2b17-11ea-8073-9ae6c2459b27.jpeg)
Example for TSP:
![tsp1](https://user-images.githubusercontent.com/57350330/71583502-66f81d00-2b17-11ea-97c0-1a15467e2716.jpeg)
![tsp2](https://user-images.githubusercontent.com/57350330/71583501-66f81d00-2b17-11ea-98c0-ca8a68462266.jpeg)


** in the gui  you can also  add node or edge and remove edge from the graph, using the add and remove from the data structure of the grapph.
when using one of this methods the gui will update immediately.
we use thread for checking when there is a change on the graph and repaint when necessary.