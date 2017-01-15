Welcome to the GraphLib wiki!

# ALGORITHMS
With this library, as example of use, two particular algorithms are provided.  

## TOPOLOGICAL SORT
One is the topological sort of a graph, that is, a linear ordering of its vertices such that if the directed edge (u,v) is present in the graph, then u appears before v in the ordering. Topological sort is only applicable to DAGs (Directed Acyclic Graphs).

The function provided here perform a topological sort in time **O(V + E)**, where V is the number of vertices and E is the number of edges. The testing program, executed with graphs up to 3000 vertices size (and up to double number of edges) throw this graphic

![](https://github.com/xplosiveFibonacci/GraphLib/blob/master/TS_analisys.png)

## STRONGLY CONNECTED COMPONENTS
The other one decompose a directed graph into its Strongly Connected Components (so we'll call this algorithm SCC). A strongly connected component of a graph G is a subset of vertices where all the vertices of the subset are reacheable from each other, that is, for every vertices of the subset, exist one path that connects both
