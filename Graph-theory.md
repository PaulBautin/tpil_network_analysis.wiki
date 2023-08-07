Graph theory is a mathematical framework that studies the properties and relationships of networks, which consist of nodes (vertices) connected by edges (links). In neuroimaging, graph theory is used to model and analyze the complex interactions between different brain regions, revealing insights into brain structure and function.

# Degree centrality

The degree centrality is a simple measure that describes the number of connections a given node has. The degree centrality values are normalized by dividing by the maximum possible degree in a simple graph n-1 where n is the number of nodes in G.
[Source](https://networkx.org/documentation/stable/reference/algorithms/generated/networkx.algorithms.centrality.degree_centrality.html#networkx.algorithms.centrality.degree_centrality)

# Betweenness centrality

Betweenness centrality of a node n is the sum of the fraction of all-pairs shortest paths that pass through n. We may assume that efficient networks carry important information, so a node with a high betweenness centrality is a node that is central to a host of important information.
[Source](https://networkx.org/documentation/stable/reference/algorithms/generated/networkx.algorithms.centrality.betweenness_centrality.html#networkx.algorithms.centrality.betweenness_centrality)

# Eigenvector centrality

Eigenvector centrality computes the centrality for a node based on the centrality of its neighbors.
[Source](https://networkx.org/documentation/stable/reference/algorithms/generate/networkx.algorithms.centrality.eigenvector_centrality.html#networkx.algorithms.centrality.eigenvector_centrality)

# Clustering coefficient

Clustering is defined here as:
![image](https://github.com/PaulBautin/tpil_network_analysis/assets/135755070/77259e4d-599b-4a0e-8d57-aa74b38a6030)

for weighted graphs. It is a measure of the fraction of possible triangles through that node that exist.
[Source](https://networkx.org/documentation/stable/reference/algorithms/generated/networkx.algorithms.cluster.clustering.html#networkx.algorithms.cluster.clustering)
