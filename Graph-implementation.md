# **Info**
To implement a directed and weighted graph we created a class for the nodes and a class for the directed and weighted graph.

Because this is our first project in Python wev'e been given a list of abstract classes that will help us to achieve our goal.

The given abstract classes are:

* **GraphInterface** - _The graph itself_.
* **GraphAlgoInterface** - _Set of algorithms_.

Also there is a main file (called Ex3_main) that help us to check if the name of our function is well written.
# **Classes**
### NodeData -
This class represent a node on the graph.

Every node contains:
* **key** - Id of the node
* **pos** - Geographic location (three coordinates = (x,y,z))
* **weight** - Weight
* **info** - Each node store some info
* **tag** - Help us in the algorithms

To be able to print a NodeData object we used the `__repr__(self)` function.

And to be able to compare between two nodes by their weight we used the function `__lt__(self, other)`, when other is another NodeData.

------
### **DiGraph** (implements GraphInterface ) -
This class represent a directed weighted graph.

To be able to get all the vertices and edges on the graph we implemented the graph using a dictionary and lists.
The nodes on the graph are stored in a dictionary: {node_id : {node_id: weight}}
The edges on the graph are stored twice
1. `__neighbors` - A dictionary that holds the nodes on the graph and each node id is actually a key, the value is another dictionary that holds all the neighbors of that node and the weight of the edges.
2. `__pointers` - Same as above but for each key the value is another dictionary of nodes that pointing to him on the graph. 

Every graph contains:
* **nodes_in_graph** - stores all the nodes that exist in the graph.
* **neighbors** - stores the collection of neighbors of a specific node with the weight of the edges.
* **pointers** - stores the collection of nodes that pointing at a specific node with the weight of the edges.
* **edge_size** - count the number of edges.
* **mc_counter** - count the number of operations of the graph.

The DiGraph contains the following functions:

`e_size(self)` - return the number of edges on the graph.  ~  (_Time Complexity_: O(1))

`v_size(self)` - return the number of nodes on the graph.  ~  (_Time Complexity_: O(1))

`all_in_edges_of_node(self, src: int)` - return a dictionary of nodes that point to the given node.  ~   (_Time Complexity_: O(1))

`add_node(self, n: int, pos: tuple)` - add node with the given key and position to the graph.  ~   (_Time Complexity_: O(1))

`add_edge(self, src: int, dest: int, w: float)` - connect two vertices with the given weight.  ~   (_Time Complexity_: O(1))

`get_all_v(self)` - returns a dictionary that contains all the nodes on the graph.  ~   (_Time Complexity_: O(1))

`remove_node(self, key: int)` - remove the node with the given key from the graph and all the edges contains this node.  ~   (_Time Complexity_: O(|E|) , when E is the number of all the edges that contains the removed node.)

`remove_edge(self, src: int, dest: int)` -  remove the edge between the two vertices. Time Complexity:  ~   (_Time Complexity_: O(1))

`all_out_edges_of_node(self, src: int)` - returns a dictionary of nodes that are neighbors of the src node. ~  (_Time Complexity_: O(1))

`get_mc(self)` - returns the number of operations on the graph.  ~  (_Time Complexity_: O(1))

------
### **GraphAlgo** (implements GraphAlgoInterface) -
The GraphAlgo class represent a set of algorithms on a directed weighted graph.

Every GraphAlgo aboject contains:
* **DiGraph g** - the initial graph.
* **int dijkstraCounter** -  counter for the dijkstra algorithm.

Also there is a static variable named: components -> A list of components, when each component is a list of NodeData.

The main purpose of the class is to be able to preform actions on the initialized graph without any problem.

The functions are:

`__init__(self, graph: DiGraph)` - A constructor, initialize the graph we want to operate on.   ~  (_Time Complexity_: O(1))

`get_graph(self)` - returns the initialized graph.  ~  (_Time Complexity_: O(1))

`set_graph(self, ng: DiGraph)` - initialize ng as the graph we operate on.  ~  (_Time Complexity_: O(|V|+|E|)) when V = number of vertices on the graph and E = number of the edges.

`shortest_path(self, id1: int, id2: int)` - find and return a list of nodes of the most efficient path from the source node(id1) to the destination node(id2). (Using the dijkstra algorithm).  ~  (_Time Complexity_: O(N^2)) when N is the number of vertices on the graph.

`dijkstra(self, start_node)` - implementation of Dijkstra algorithm.  ~  (_Time Complexity_: O(N^2)) when N is the number of vertices on the graph.

    The purpose of using the dijkstra algorithm is to find the most efficient 
    path from a source node the another on the graph.
    
`save_to_json(self, file_name: str)` - Save the current graph as a text file (in Json format) on the given path.

`load_from_json(self, file_name: str)` - load a graph from a text file with Json format.

`connected_component(id1: int)` - returns the component that contains id1.   ~  (_Time Complexity_: O(|V|*|E|)) when V = number of vertices on the graph and E = number of the edges.

`connected_components(self)` - returns a list of the components of the graph. ~  (_Time Complexity_: O(|V|*|E|)) when V = number of vertices on the graph and E = number of the edges.

`plot_graph(self)` - By using the Matplotlib library we can draw the graph and present it visually, when the color of a node id is Green, and the color of node is red.
If there are nodes with no position, the first random node will be at (0,0,0) and all the other nodes with no position will be as far as 10 positions from a random node.

`bfs(self, src: NodeData, list_i: [NodeData], in_or_out: bool)` - Implementation of bfs algorithm.  ~  (_Time Complexity_: O(|V|+|E|)) when V = number of vertices on the graph and E = number of the edges.

    In this project we used bfs algorithm to get the strongly connected components.
    The implementation contains an if statement that check if we want to travel
    across the neighbors of a node, or across the pointers to that node.

`scc_check(self)` - connected_components() use this function to find the components of the graph, this achived by using the bfs algorithm on every unvisited node on the graph twice, once on the original graph, and the second time when we flipping the edges.
  ~  (_Time Complexity_: O(|V|*|E|)) when V = number of vertices on the graph and E = number of the edges.

`restoreNodes(self)` - restore the nodes info.

