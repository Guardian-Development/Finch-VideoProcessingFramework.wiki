# Microservice Architecture for Scalability, Agility and Reliability in E-commerce
### Wilhelm Hasselbring, Kiel University

## Abstract
- Microservice architectures provide small services that can be scaled independently of each other 
- Must have autonomous quality assurance by using continous integration and deployment 

## Introduction 
- Key concepts when developing microservices:
    - Vertical decomposition for microservices: systems should be self contained 
    - Loose coupling and eventual consistency: decentralizing responsibility for data across microservices
    - Use microservices for scalability and fault tolerance 
    - Use microservices with DevOps for continous deployments to production and quality assurance

## Key Points
- Microservices allow picking the right tool for the job
- Must avoid code sharing across vertical strips of the platform
- Have only the most abstract utility functions shared allowing teams to scale and work individually
- Microservices talk through a service layer, Apache Kafka in their use case