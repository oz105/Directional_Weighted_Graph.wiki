**Welcome to the Directional_Weighted_Graph wiki!**

Directed weighted graph is a graph that is made up of a set of vertices connected by edges, where the edges have a direction associated with them.

This project deals with Directed Weighted Graph the in the first part we create one class called NodeData that that implements the interface called node_data and represent the vertex
in the graph another class we created is EdgeData that implements the interface called edge_data and represent edge in the graph.

The class DWGraph_DS implements the interface called directed_weighted_graph, and create a new type of object.
That class allow you to make things in your graph . 

### the methods we have in this Class are :
1. getNode - we need to give this method a key of the node we want and this will return the node or null if there is not node with such key .
2. hasEdge - we need to give 2 keys of nodes and if there is an edge between them it will return true , and false otherwise. 
3. getEdge - we need to give 2 keys of nodes and it will return  the edge , if there is not such edge it will return null . 
4. addNode - we need to give this method an object of node data that we want to add to the graph if there is such key will do nothing , add it otherwise.
5. connect - we need to give 2 keys src -> dest , the first key will be the source and the second will be the destntion and weight and than it will make 
             an edge between this keys and the weight of this edge will be the weight we put in.
6. getV -  we dont need to give this method nothing it will return a Collection of nodedata - meanning all the vertices of the graph.
7. getE -  we need to give this method a key of node and it will return a Collection of all his edges that this key is the source of this edges to his 
           neighbors.
8. removeNode - we need to give this method a key and it will delete the node from the graph including all his edges comes to him and from him . 
9. removeEdge - we need to give this method 2 keys src -> dest , the first key will be the source and the second will be the destntion and it will remove 
                the specific edge between them if there is no edge like this it will do noting.
10. nodeSize - this method will return the number of the vertices in the graph .
11. edgeSize - this method will return the number of the edges in the graph .
12. getMC - this method will return the number of the changes in the graph .
13. equals - we need to give this method a weighted_graph and it will return true if this graph and the graph we gave is the same . 







   In this project there is 2 parts 


