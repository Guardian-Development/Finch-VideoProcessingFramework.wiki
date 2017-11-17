# A Comparitive Evaluation of Unsupervised Anomaly Detection Algorithms for Multivariate Data
### Markus Goldstein, Seiichi Uchida

## Abstract
- Evaluation of algorithms for unsupervised learning of anomalies in data sets 

## Types of Anomalies 
- Local anomaly: only anomalous when compared with its closest neighborhood 
- Micro cluster: a small cluster of points deviating from the main neighbourhoods
- Point anomaly detection: detecting single anomalous instances in a larger dataset
- Collective anomaly: anomalous situation represented as a set of many instances 
- Contextual anomalies: a point can be seen as normal, but when given context, turns out to be an anomaly

The transformation from a collective anomaly detection problem to a point anomaly detection problem, and the resulting shift in the data, is called the generation of a Data view. 

## Available Algorithms 
- Nearest neighbour based techniques
- Clustering based methods 
- Statistical algorithms 
- Subspace techniques 
- Neural Networks 
- Support Vector Machines 

## Paper Algorithms
### k-NN Global Anomaly Detection
- Focuses on global anomalies 
- For every record in the dataset the k-nearest neighbour has to be found and an anomaly score computed from this. Either distance to the kth nearest neighbour is used, or the average distance to all of the k-nearest neighbours is used. 

### Local Outlier Facotr (LOF)
- Local anomaly detection 
- Is a ratio of local densities, anomalies with low densities will have large scores 
- Where local anomalies are not of interest this algorithm will generate a lot of false positives 

### Connectivity-Based Outlier Factor
- Similar to LOF however does not assume that data points or positioned in a sphere shape around a k neighbour
- Instead uses a shortest path approach, called the chaining distance, which is the minimum of the sum of all distances connecting all k neighbours and the instance 

### Influenced Outlierness 
- LOF fails scoring of instances near borders correctly when k densities differ
- This uses besides the k nearest neighbour additionally a reverse nearest neighborhood set. For ocmputing the INFLO score both neighborhood sets are combined
- It is possible to compute more accuratly anomaly scores when clusters of different densities are close to each other 

### Local Outlier Probability 
- This outputs an anomaly probability rather than a score, which results in better comparisons between different data sets 
- It computes a local density score similar to LOF, but applies a normallisation and a Gaussian error function to compute the probabiltity
- Can still present problems when generalising to other data

### Local Correlation Integral 
- No nice way of predicting k for the given algorithms. This tries to resolve this by using a maximisation approach
- The idea is that all possible values of k are used for each record and finaly the maximum score is taken 
- To do this it defines an r neighbourhood where r is the radius which is expanded over time 
- Has complexity of O(N^3) so very slow for large data sets 

### Approximate Local Correlation Integral 
- Realises how slow the previous algorithm was and attempts to improve it 
- Uses quad trees to speed up the couting of the two neighbourhood
- This algorithm can be very hit and miss based on the number of quad tres you select to use, if you use N you get good results but are back to O(N^3) complexity, less than N gives unreliable and often unacceptable results 

### Cluster Based Local Outlier Factor 
- Uses clustering in order to determine dense areas in the data and performs a density estimation for each cluster afterwards 
- K means usually used to cluster due to its low time complexity 
- After clustering a heuristic is used to classify the clusters into small and large clusters
- An anomaly score is computed by the distance of each instance to its cluster centre multiplied by the instances belonging to its cluster, for small clusters the distance to its local large cluster is used 
- This is a non deterministic algorithm and thus the resulting anomaly scores can be different on multiple runs
- Algorithm is still extremely sensitive to the k parameter

### Local Density Cluster-Based Outlier Factor
- Estimates the clusters denisites by assuming a sphericla distribution of the cluster members
- K means clustering is performed first as well as the following procedure of seperating the clusters into small and large clusters
- Then for each cluster the average distance for all cluster members to the centroid is calculated
- Finally the score is computed by dividing the distance of an instance to its cluster centre by the average distance 
- A score of 1.0 or below will be assigned to normal instances 

### Clustering-based Multivariate Gaussian Outlier Score 
- The local density estimation is performed by estimating a multivariate Gaussian model, whereas the Mahalanobis distance serves as a basis for computing the anomaly score
- k means clustering then seperation into small and large clusters is performed first 
- Then for each cluster the covariance matrix is computed 
- The score is then computedwith Mahalanobis distance, however this can leave to large scores so a few different post calculation methods are applied: 
    - Reduction: covariance is computed twice, after first iteration outliers are removed
    - Regularisation: the covariance matrix is a weighted sum of the covariance matrix of the cluster and the global covariance matrix 
    - Minimum Covariance Determinant: estimate a compact covariance matrix by a brute force search for normal records. (not used on large datasets)

### Histogram-Based Outlier Score (HBOS)
- Simple statistical anomaly detection algorithm assuming independence of the features 
- For each feature of the dataset a histogram is created 
- For each instance in the dataset the inverse height of the bins it resides of all features are multiplied
- Very popular in intrusion detection where a histogram of normal behaviour is learned
- The number of bins k need to be defined 
- Allows 2 creation modes for the bins: 
    - Static bin sizes with a fixed bin width 
    - Dynamic bins such that the number of bins is approximately the same 

### One-Class Support Vector Machine 
- Intend to seperate the origin from the data instances in the kernel space whic hresults in some kind of complex hulls describing the normal data in the feature space 
- Adopted to unsupervised learning by using a soft margin 
- Trained using the dataset then each instance of the dataset is scored by a normalisation distance to the determined decision boundary 
- They are also modified to allow explicitly dealing with outliers during training
- Idea is that outliers contribute less to the decision boundary than normal instances 

## Robust Principle Component Analysis 
- Used for detecting sub spaces in data sets 
- Therefore, deviations from the normal sub spaces may indicate anomalous instances 
- Calculates the covariance matrix twice based on the Mahalanobis distance 
- Once principle components are determined, the question is which components should be used to score the anomolies 
- Using major components show global deviation from the majority of the data whereas using minor components can indicate smaller local deviations

## Findings 
- HBOS good for real time applications

### Nearest Neighbour Algorithms
- Low general performance of all algorithms on high dimensional data
- The curse of dimensionality leads to poor results for k > 5 
### Clustering Based Algorithms
- CBLOF performs poorly in all cases 
- Local methods perform worst on global anomaly detection tasks 
- CMGOS-Red performed well 
- Nearest neighbour performs best in practice than clustering algorithms 
- HBOS worked well on larger global sets 
- SVMs performed averagly but not outstanding

## Conclusion
- Local anomolay detection algorithms perform poorly on dataets with global anomolies by generating many false positives 
- Global anomoly detection perform average on local anomolies 
- Use nearest neighbour algorithms if computation time isnt an issue
- Clustering should be used for real-time settings 
- uCBLOF performs best for clustering algorithms 
- HBOS works really well when looking for global anomolies and is really fast


