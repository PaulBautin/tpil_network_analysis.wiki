Graph theory is a mathematical framework that studies the properties and relationships of networks, which consist of nodes (vertices) connected by edges (links). In neuroimaging, graph theory is used to model and analyze the complex interactions between different brain regions, revealing insights into brain structure and function.

# Degree centrality

The degree centrality is a simple measure that describes the number of connections a given node has. The degree centrality values are normalized by dividing by the maximum possible degree in a simple graph n-1 where n is the number of nodes in G.

# Betweenness centrality

Betweenness centrality of a node
is the sum of the fraction of all-pairs shortest paths that pass through

where
is the set of nodes,
is the number of shortest
-paths, and
is the number of those paths passing through some node
other than
. If
,
, and if
,
[[2]](https://networkx.org/documentation/stable/reference/algorithms/generated/networkx.algorithms.centrality.betweenness_centrality.html#rc26535240760-2).
# Eigenvector centrality

# Clustering coefficient

Clustering is defined here as:
![image](https://github.com/PaulBautin/tpil_network_analysis/assets/135755070/77259e4d-599b-4a0e-8d57-aa74b38a6030)

for weighted graphs. It is a measure of the fraction of possible triangles through that node that exist,
