# SmartCityConnect

## Project description
SmartCityConnect is a Java console application for planning and managing a sample city's road network. It demonstrates hashing and graph algorithms for location lookup, road-network representation, connectivity checks, minimum spanning trees, emergency routing, and fire-station planning.

**Course:** Data Structures Lab (CS 216L)  

## City network graph
The following graph is generated from the locations and roads stored in `data/city.txt`. Edge labels show road distances in kilometres. `H` means hospital and `N` means a normal location.

![SmartCityConnect city graph](assets/city_graph.png)

## Project structure
```text
SmartCityConnect/
├── src/
│   ├── Main.java
│   ├── Graph.java
│   ├── HashTable.java
│   ├── Location.java
│   ├── Edge.java
│   ├── MinHeap.java
│   └── DisjointSet.java
├── data/
│   └── city.txt
├── assets/
│   └── city_graph.png
├── Screenshots/
│   └── (add the six real console screenshots here)
└── README.md
```

### 1. Location Directory – Hashing
 locations and the custom hash table. The hash table uses a string hash function and separate chaining.



### 2. City Map – Graph Representation
 locations, adjacency list, adjacency matrix, road addition/removal options, and busiest junction option.



### 3. Network Check – BFS and DFS
 BFS and DFS traversal from a chosen starting location, checks connectivity, and finds a route with the fewest roads using BFS.



### 4. Fibre Network Planner – Kruskal and Prim
Minimum spanning tree roads and total cable length using Kruskal's algorithm (with Disjoint Set) and Prim's algorithm (with a custom Min-Heap).



### 5. Emergency Dispatch – Dijkstra
Shortest distances from the selected emergency location and identifies the nearest reachable hospital with its route.



### 6. Fire Station Planner – Floyd-Warshall
All-pairs shortest distances and recommends a location based on the smallest farthest shortest distance.


## Data structures and algorithms
- **Hash Table:** custom string hash function with separate chaining.
- **Graph:** adjacency matrix and adjacency list.
- **BFS:** breadth-first traversal and fewest-road route.
- **DFS:** depth-first traversal and connectivity check.
- **Kruskal:** minimum spanning tree using a custom Disjoint Set (Union-Find).
- **Prim:** minimum spanning tree using a custom Min-Heap.
- **Dijkstra:** single-source shortest paths using a matrix-based implementation.
- **Floyd-Warshall:** all-pairs shortest paths.

## Time complexity
Let `V` be the number of locations and `E` the number of roads. Complexities below describe the algorithms as implemented in this project (the graph uses an adjacency matrix).

| Data structure / algorithm | Time complexity | Explanation |
|---|---:|---|
| Hash function | O(L) | `L` is the number of characters in the location name. |
| Hash table search / insert / delete | Average O(L + α), worst O(L + V) | Separate chaining; `L` is key length and `α` is the load factor. A long chain can require linear time. |
| Build adjacency list from matrix | O(V²) | Scans the full matrix. |
| BFS traversal | O(V²) | Each visited vertex scans a full matrix row. |
| DFS traversal | O(V²) | Each visited vertex scans a full matrix row. |
| Connectivity check | O(V²) | Uses matrix-based DFS. |
| Fewest-road route (BFS) | O(V²) | Uses BFS over the adjacency matrix. |
| Dijkstra | O(V²) | Finds the next minimum by scanning vertices and scans matrix rows. |
| Floyd-Warshall | O(V³) | Three nested loops over vertices. |
| Kruskal | O(E² + E·V) | Edges are sorted with bubble sort; the conservative bound allows linear-time Union-Find operations. |
| Prim | O(V² + E log E) | Matrix scans plus Min-Heap insert/remove operations. |

## Files
- `Main.java`: loads the city data and starts the menu.
- `Graph.java`: graph representation and graph algorithms.
- `HashTable.java`: custom hash table using separate chaining.
- `Location.java`: stores a location's name and type.
- `Edge.java`: stores a road's endpoints and weight.
- `MinHeap.java`: custom minimum heap for Prim's algorithm.
- `DisjointSet.java`: Union-Find structure for Kruskal's algorithm.
- `data/city.txt`: city locations and road distances.


