The data structure of the project is build from 3 main classes : nodeData , edgeData, DGraph.
NodeData – this class implements node_data interface.
In this class we build the nodes of the graph , every node had a several properties : 
*Key – the key is the " I.D." of the node , every node have a different key , we use that key to build edges and find edges etc.
*Weight – the weight of the node is" the price you pay to go through this node" , we use the weight on the algorithms.
*Point 3D – the location of the node on the Graph.
*Tag – the color of the node , we use it also on the algorithms to check if we visit this node yet or not.
*Info – info is a string representing the information we want to represent about the node.
In this class we have a few standard builders of nodes , setters and getters as like set the location of the node to a given point , set the weight of the node , set the info etc.

edgeData – this class implements edge_data interface.
In this class you can build a weighted directed edges between the nodes of the graph , every edge have many properties :
Node_data key – the key is the I.D of the edge .*
*Node_data src – the source of the edge , where the edge is coming from.
*Node_data dest – the destination of the edge -, were the edge is going.
*Weight – the weight of the edge represent  "the price" you pay to go through te edge.
*Info – string representing info you want to show about the edge.
*Tag – the color of the edge , we use it also on the algorithms to check if we visit this node.

Every edge is unique , the graph is  a directed graph  , so  the edge a—b is different from the edge b—a .
In this class we have a few standard builders of edges , setters and getters as like set& get  the weight of the edge  to a given weight  , set & get the info etc.

DGraph – this class implements the graph interface.
In this class we build the graph using the nodes and edges representing above.
For building the graph in an  efficient way we use Hashtable of nodes , and Hashtable of edges.
The key of the nodes and edges  hash is the key  writing above.
In DGraph we have getters&setters  and  a few methods ,  for example:
 getE – this method give you all edges getting out of a given node.
getV- give you a collection (shallow copy) of all nodes in the graph.
getEdge(int src , int dest)-  return the data of the edge between src to dest if exist , else return null.
Get node(int key)- return the node_data by the given key.
Void addNode(node_data n)- add a new node to the graph.
Void connect(int src , int dest , double w)- make a new edge between src to dest with the given weight. If there is an edge do nothing., if one of the nodes does not exist do nothing.
Node_data removeNode(int key)-  remove a node from the graph (by the given key) , and remove all edges coming&getting out of this node.
Edge_data removeEdge(int src , int dest)- remove the edge between src to dest if exist.
Int getMC()-mode count  , this method is for testing to check changes in the graph. 


*This implementation is the way we choose to do , you can also implements it in the way you want or use our implementation.

