Algorithms:
	In this package we give you the option to make some algorithms on your graph, we also test the algorithms in our Junit tests.
All algorithms implemented in our project: 
Void init (graph g) - init our graph to g, give you the option to make all algorithms on g.
Graph copy ()- deep copy of our graph. 
Void init (String file_name):  init a graph from the given file.
In our implementation we use "bits file"- the graph saved to a file in bits words, that means you can't understand what saved but the program on your computer knows how to read the graph. We use FileInputStream & ObjectInputStram. 
Void save (String file_name):  save our graph to txt file with the given name, using the method mentioned above (bits file).
Boolean isConnected ()- check if the graph is connected, this method returns true only if there is a path from every node to other node in the graph.
In this algorithm we use DFS algorithm –" https://en.wikipedia.org/wiki/Depth-first_search".
double shortestPathDist (int src, int dest)- this algorithm return number that represent the shortest path between node a that his key is src, to node b that his key is dest.
The way the algorithm works:
 * define the weight of all nodes to be max value.
*set the tag of all nodes to be 0 – that means we didn’t visit in this node yet.
*set node src tag to be 1, and the weight to be 0, and add him to queue
* check all edges getting out of this node and add the dest nodes to the queue change their tag to 1.
*check all nodes above, if the weight of every dest is more than the edge and src weight, change the weight of the node to be src weight+ edge weight.
* remove the first node from the queue
*do the algorithms on the next node in the queue, until the queue is empty.
On the end of this algorithm we have all nodes weight that represent the shortest path from src node. This method returns the weight of dest node.
List<node_data> shortestPath (int src, int dest)- this algorithm returns the shortest path between src to dest – as a list:  src--> n1-->n2-->...dest.
this algorithm uses the algorithm above.
 the change is that in every node that we changed his weight we add to his info the key of src node that change his weight. In the end of the algorithm we will have for every node the src node of him – where we came from to this node.

List<node_data> TSP(List<Integer> targets)- in this algorithm we check if there is a path between list of nodes, if there is a path, we return him.
The implementation of this algorithm:
*Take the first int from the list and check if there is a node in our graph that his key is the given int, if there isn't throw "there is no path".
* Take the second int from the list and do the same.
* Check if there is a path between the two nodes above using shortestPath algorithm.
*If there is a path:
* Change src to be the dest node, dest node is the next integer of the list.
*if we finished the list so there is a path return him
*if there is no path between src to dest:  break and shuffle the collection, try again the algorithm.
*if there is no path after 10 shuffles return "there is no path"



