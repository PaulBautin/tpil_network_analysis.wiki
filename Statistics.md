# Intro to stats in Neuroimagery

# Network Based Statistics (NBS)

Network-based statistics (NBS) is a statistical method used in neuroimaging to analyze brain connectivity and identify significant differences in brain networks between different groups or conditions. The goal is to identify specific connections or brain regions that show significant differences between the groups or conditions. The NBS approach involves the application of a statistical threshold to the connectivity data to identify connections or edges that are significantly different. It groups significant connections into clusters, which provides a more meaningful and interpretable analysis of brain networks (this approach helps reduce the number of statistical tests and improves sensitivity to detect meaningful differences in brain networks). To control for multiple comparisons and false positives, permutation testing is used to determine the significance of observed differences.

Serin, E., Zalesky, A., Matory, A., Walter, H., & Kruschwitz, J. D. (2021). NBS-Predict: A prediction-based extension of the network-based statistic. NeuroImage, 244, 118625. https://doi.org/10.1016/j.neuroimage.2021.118625

# NBS-Predict

# Z-Score
the z-score (also known as the standard score) is a measure that quantifies how many standard deviations a data point is away from the mean of the data set. It is used to standardize data and compare individual data points to the overall distribution.

The formula for calculating the z-score for a data point (X) in a data set with mean (μ) and standard deviation (σ) is:

z = (X - μ) / σ

The z-score tells you the number of standard deviations the data point is above or below the mean. If the z-score is positive, it means the data point is above the mean, and if it is negative, it means the data point is below the mean. A z-score of 0 indicates that the data point is equal to the mean.

The z-score is useful for comparing data points from different data sets with different means and standard deviations. By standardizing the data, you can compare relative positions of data points within their respective distributions. Additionally, z-scores are often used to identify outliers, as data points with z-scores far from zero are considered unusual compared to the rest of the data.
