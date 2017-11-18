# Real-Time Network Anomaly Detection System Using Machine Learning 
### Shuai Zhao, Mayanka Chandrashekar et al, University of Missouri-Kansas City

## Abstract
- Proposes a system for real-time network traffic anomaly detection using machine learning 
- Utilises Apache Storm, Apache Kafka, Apache Hadoop 

## Architecture
- Data Collection: comes from 4 core switches on the campus network 
- System Data Processing Architecture: 
    - Use Hadoop for data storage with HDFS, with HDFS serving as a flow data producer 
    - Kafka as central data backbone for distributed flow data. Kafka emits data into Storm for anomolay detection
    - Storm for distribued real-time processing of data 
- Allows batch processing for the data saved by Kafka and HDFS, and real-time processing by analysing each switch streaming flow data with Kafka and Storm
- The Storm configuration is then mapped to Kafka topics, with the Storm consiting of: 
    - Kafka spout 
    - Data pre-processing bolt (allows data transformation and filtering)
    - Anomaly detection bolt (finds anomalous traffic)
    - Machine learning bolt (implemented using a Weka machine learning tool)

## Machine Learning 
- Used: 
    - Naive Bayesian 
    - Support vector machines
    - Decision Tree
- All supervised learning models, so not useful for our problem