Filtering is an important part of tractography analysis. Indeed, due to sensitivity issues and the complexity to accurately draw white matter fiber paths (1), many tracts obtained are false-postivies and do not exist in reality. Filters must be applied judiciously to remove most of the false-positive tracts and keep only tracts that are reproducible and trustworthy. Here is a list of different filters and their description.

(1) Rheault, F., Poulin, P., Valcourt Caron, A., St-Onge, E., & Descoteaux, M. (2020). Common misconceptions, hidden biases and modern challenges of dMRI tractography. Journal of Neural Engineering, 17(1), 011001. https://doi.org/10.1088/1741-2552/ab6aad

# COMMIT2

It is a procedure to correct for streamline redundancy. For example, a tract with one important streamline that has a considerable length will be attributed the same weight than another tract with many redundant streamlines of lesser length. Important and reliable connections are no longer based on the number of streamline counts, but rather on their capacity to explain the signal. Therefore, a tract with small COMMIT2 weight won't have much to explain the signal (few important streamlines, short length) and will generally be considered less reliable to represent the actual anatomical tracts, whereas a tract with a big COMMIT2 weight explains much of the signal in the form of numerous, important and lengthy streamlines (indicating that it is a trusted tract). 

Schiavi, S., Ocampo-Pineda, M., Barakovic, M., Petit, L., Descoteaux, M., Thiran, J.-P., & Daducci, A. (2020). A new method for accurate in vivo mapping of human brain connections using microstructural and anatomical information. Science Advances, 6(31), eaba8245. https://doi.org/10.1126/sciadv.aba8245


# Distance-dependent filter

# Scilpy filters

It is a filter that only keeps edges that have at least 1 streamline for at least 90% of the population. It then only keeps edges that have at least 20 mm of average streamline length in 90% of the population.
