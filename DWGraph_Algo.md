As we say in the Home page the class DWGraph_Algo implements the interface dw_graph_algorithms, and create a new type of object. That class allow you to Run functions on the graph ץ

### the methods we have in this Class are :
1. init - this method initialize the graph, which this set algorithms operates on .
2. getGraph - this method will return the DWGraph of which this class works on . 
3. copy - this method will return a DWGraph with will be deep copy of the graph we init .
4. isConnected - this method will check if the graph is Connectivity or not by use BFS 2 Ways algorithm we will explain about this algorithm below.
5. shortestPathDist - we need to give 2 keys of nodes and this method will returns the weight of the shortest path between them 
                      if no such path it will returns -1. Use in Dijkstra algorithm we will explain about this algorithm below.
6. shortestPath - we need to give 2 keys of nodes and this method will reurns a List of nodes of the shortest path between them
                  if no such path it will returns null. Use in Dijkstra algorithm we will explain about this algorithm below.
7. save - saves this DWGraph to the given file name svae it in Json file.
8. load - This method load a graph to this graph algorithm . if the file was successfully loaded will return true otherwise return false.need to give 
          this method Json file.




**BFS 2 Ways**
First of all, there is a method that didn't come from the interface, but if helps the method that the interface does contain. This boolean method named bfs, it gets a node named node from the graph, first we change all of the tags of the nodes in the graph to -1. Then, by using a queue named q, we change the tag of every node we get to 1, very time the bfs changes a node's tag is add it to the q. We start with the original node, put it in the q and that start a loop going throw all of his neighbors and set their tag to be 1, adding them to the q, we keep a counter that represent the number of nodes we have seen so far. At the end of the original node neighbors, we take him out of the q, and start going throw the next node in the q's neighbors. We do so again and again, count the nodes we have seen until the q is empty, then we know we have reached every node possible. If the counter equals to the number of nodes in the graph than we found a node that has path to every other node in the graph, and the tags of all the nodes are 1. Then the bfs restart the counter and the q, and it do all the process again only this time he go through all the reverse edges in the graph and count all the nodes we have seen so far, this time the tag will change to 2. By that we check if there's a path from every node in the graph to the given node, and path from him to every other node. Then the bfs algorithm ends and return true if the counter equals to the number of nodes in the graph. There is a Boolean method that checks if the g of this GraphAlgo is connected. This method uses the bfs algorithm by sending a random node. If the bfs return true if the graph, and false if it's not.

**Dijkstra**
this method implements the Dijkstra algorithm. in this method we will mark all the nodes as unvisited (Tag = 0 -> means unvisited) and we will mark the weight of every node as infinity (Weight = Double.MAX_VALUE) we will create a PriorityQueue that will be give Priority base on the smallest weight During the algorithm for every node we will saved 3 things his weight form the src node - this will be store in the weight and from who he gets that weight - this will be store in the info (the key of the node) and if we visit in some node - this will be store in the tag. and when we first visit in some node (means his tag = 0 ) we add him to the PriorityQueue . the algorithm ends when the PriorityQueue is empty . In the end of the algorithm each node will hold 3 things 1.the smallest weight from src node - will be store in the weight. 2.from who he gets this weight - will be store in the Info. 3.if the node have been visited or not - will hold in the tag.


![](https://github.com/oz105/Directional_Weighted_Graph/blob/master/Wiki%20Images/graph%20algo%20use.png)