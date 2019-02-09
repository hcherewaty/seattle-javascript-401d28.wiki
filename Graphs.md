# Graphs

A graph is a non-linear data structure consisting of vertices.  The vertices may, or may not, be connected by line segments called edges.

## Terminology

* Vertex:  aka a node (though preferred term is vertex) that is a data object. It can have zero or more adjacent vertices.
* Edge:  A connection (line segment) between two vertices.
* Neighbor:  adjacent nodes are neighbor nodes (connected by an edge).
* Degree:  The number of edges connected to a vertex.

## Undirected Graphs

A graph where each edge is undirected or bi-directional; meaning that the graph does not move in any direction.

Example: A--C--B
         |  |  |
         D--E--F
This graph contains 6 vertices and 7 undirected edges.
Vertices:  {a, b, c, d, e, f}
Edges:  {(a,c),(a,d),(b,f),(c,e),(d,e),(e,f)}
No directions are given to point to any specific vertex.

## Directed Graphs

Aka 'Digraph' is where every edge is directed; meaning the the graph has direction -- each vertex is direct at another vertex, with specific requirement of the next vertex to be referenced.

Example: A-->C<--B
          ^  ^
          |  |  |
             *   *
         D-->E-->F
* represent arrows pointing down.
This graph has 6 vertices and 8 directed edges.
Vertices:  Vertices:  {a, b, c, d, e, f}
Edges:  {(a,c),(a,d),(b,f),(c,e),(d,e),(e,c)(e,f)}

## Complete
A graph where all vertices are connected to all other vertices.

## Connected
A graph where all vertices have at least one edge.

## Disconnected
A graph where some vertices may not have edges.

## Acyclic
A cycle is when a vertex can be traversed through (an potentially) end up back at itself.  Acyclic graphs have no cycles.

## Cyclic
A graph that has cycles.

Graphs are represented through Adjacency Matrix (2D array) or Adjacency List (collection of linked lists or array that lists all of the other vertices are connected)

## Weighted Graphs
A graph that has numbers assigned to its edges.

## Traversals
Breadth First -- Depth First 