# Unsupervised Learning Techniques for an Intrusion Detection System
### Stefano Zanero, Milan, Italy

## Abstract
- Propose a 2 tier architecture for detecting anomalies in network traffic 
- First tier is an unsupervised clustering algorithm which reduces the network packets payload to a tractable size 
- Second tier is a traditional anomaly detection algorithm, whose efficiency is improved by the availability of data on the packet payload content 

## Architecture 
- Used unsupervised algorithms because they provide:
    - Outlier detection: can identify strange observations in a wide range of phenomena
    - Generalisation: resist polymorphic attacks (attack vectors arrive in different order but constitute the same anomaly)
    - Unsupervised learning: don't require expert knowledge or labelling of data 
    - Adaptation: tune algorithms to the specific network which reduce the number of false positives
- Tests have also shown that traditional dimension-reduction techniques, such as dimension scaling algorithms or principal component analysis are ineffective as they compress outliers and that is the opposite of what we want to achieve

## Clustering the Payload 
- They used 3 commonly used approaches:
    - K-means algorithms 
    - Principle direction partitioning
    - Kohonens self organising maps algorithm 

## Findings 
- K-means algorithm does not behave as well as the other two algorithms. Also the random initialisation of the algorithm makes it unpredictable as it converges radily to a local minimum in the distribution of the centroids. It is the fastest algorithm tested however.
- self organising maps algorithm works the best, closely followed by principle direction partitioning which is hampered by its performance problems 