# Foreword
* K-means and K-medoids methods: \
  Clusters are groups of data characterized by a small distance to the cluster center. An objective function, typically the sum of the distance to a set of putative cluster centers, is optimized until the best cluster centers candidates are found. 
  >  Problem: because a data point is always assigned to the nearest center, these approaches are not able to detect nonspherical clusters.
* Distribution-based methods: \
  These methods attempt to reproduce the observed realization of data points as a mix of predefined probability distribution functions.
  > Problem: the accuracy of such methods depends on the capability of the trial probability to represent the data.
* DBSCAN (Density-based Spatial Clustering of Applications with Noise): \
  DBSCAN chooses a density threshold (ε), discards as noise the points in regions with densities lower than this threshold (MinPts), and assigns to different clusters disconnected regions of high density.
  > Problem: choosing an appropriate threshold can be non-trivial.
