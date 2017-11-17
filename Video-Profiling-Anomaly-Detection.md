# Video Profiling for Anomoly Detection
### Tao Xiang, IEEE, and Shaogang Gong

## Abstract
- A framework is proposed for automatic behaviour profiling without any manual labelling of the training data set
- Similarity between behaviour patterns are measured based on modelling each pattern on discrete-scene event detection
- The natural grouping of patterns is discovered through a spectral clustering algorithm with unsupervised model selection and feature selection based on the eigenvectors of a normalised affinity matrix
- Composite generative behaviour model is constructed that is capable of generalising from a small training set to accomodate for variations in unseen data
- A runtime accumulative anomoaly measure is introduced to detect abnormal behaviour, normal behaviour is recognised when sufficient video evidence has become available, based on an Online Likelihood Test method. 

## Introduction 
Novel framework is introduced for fully unsupervised behaviour profiling and online anomoaly detection: 
- A scene event-based behaviour representation: each behaviour pattern is modeled using a Dynamic Bayesian Network, which allows for time warping and can measure the affinity between behaviour patterns
- Behaviour profiling based on discovering the natural grouping of behaviour patterns using the relevant eigenvectors of a normalised behaviour affinity matrix: to determine the number of clusters when grouping behaviour a novel feature selection algorithm is chosen to allow for filtering of uneccessary eigenvectors
- A composite genrative behaviour model using a mixture of Dynamic Bayesian Networks: accomodates well the variations in the unseen normal behaviour patterns allowing for more accurate abnormal classification
- Online anomaly detection using a runtime accumulative anomaly measure and normal behaviour recognition using an Online Likelihood and Ratio Test method: determines how normal/abnormal an unseen behaviour pattern is on the fly 

## Stages
- Paper goes through the various stages used to implement this, worth reading through again after some further understanding of concepts.