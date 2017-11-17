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

## Local Outlier Probability 
- This outputs an anomaly probability rather than a score, which results in better comparisons between different data sets 
- It computes a local density score similar to LOF, but applies a normallisation and a Gaussian error function to compute the probabiltity
- Can still present problems when generalising to other data

## Local Correlation Integral 
- No nice way of predicting k for the given algorithms. This tries to resolve this by using a maximisation approach
- The idea is that all possible values of k are used for each record and finaly the maximum score is taken 
- To do this it defines an r neighbourhood where r is the radius which is expanded over time 
- Has complexity of O(N^3) so very slow for large data sets 

## Approximate Local Correlation Integral 
- Realises how slow the previous algorithm was and attempts to improve it 
- Uses quad trees to speed up the couting of the two neighbourhood
- This algorithm can be very hit and miss based on the number of quad tres you select to use, if you use N you get good results but are back to O(N^3) complexity, less than N gives unreliable and often unacceptable results 

## Cluster Based Local Outlier Factor 
//todo

