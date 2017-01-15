**CAUTION! These two algorithms mentioned here are not original. They are both extracted from T. H. Cormen, C. E. Leiserson, R. L. Rivest y C. Stein. Introduction to Algorithms. Third edition **

# ALGORITHMS
With this library, as example of use, two particular algorithms are provided.  

## TOPOLOGICAL SORT
One is the topological sort of a graph, that is, a linear ordering of its vertices such that if the directed edge (u,v) is present in the graph, then u appears before v in the ordering. Topological sort is only applicable to DAGs (Directed Acyclic Graphs).

The function provided in this library performs a topological sort in time _**O(V + E)**_, where V is the number of vertices and E is the number of edges. The testing program, executed with graphs up to 3000 vertices size (and up to double number of edges), throw this graphic

![](https://github.com/xplosiveFibonacci/GraphLib/blob/master/images/TS_analisys.png)

The topological sort algorithm works as follows: A depth first search is executed over the graph, with the aim of calculate the finished times of each vertex (that is, the time in which all the children of a given vertex have been visited). This takes O(V + E) time, since we have to go over the entire graph. Once we have calculated this, we need to return the vertices ordered by time. Since to sort a collection of items (vertices in this case) could be expensive, we can integrate the sorting into the search, taking advantage of the fact that the vertices will finished in the order we are looking for! Then, we just need to push in a container (in this case a list) the vertices as they finish.

Note : _time is a discrete measure of the steps given in a graph search. Time is 0 when the search begins an is increased every time a step is taken._

## STRONGLY CONNECTED COMPONENTS
The other one decompose a directed graph into its Strongly Connected Components (so we'll call this algorithm SCC). A strongly connected component of a graph G is a subset of vertices where all the vertices of the subset are reacheable from each other, that is, for every pair vertices of the subset, exist one path that connects both

The function provided in this library performs a decomposition into SCC in _**O(V+E)**_ time, where V is the number of vertices and E is the number of edges. The testing program, executed with graphs up to 3000 vertices size (and up to double number of edges) throw this graphic

![](https://github.com/xplosiveFibonacci/GraphLib/blob/master/images/SCC_analisys.png)

The SCC algorithm make use of two depth first search: one on the original graph, and one on the transpose graph of the original. In an adjacency-list representation of a graph, takes time O(V+E) to compute the corresponding transpose, since it needs to travel throw each adjacency list(|E|) of each vertex(|V|). As we have seen before, a depth first search takes O(V+E) time too, so the total time is 2 * (O(V+E)) = O(V+E)


