# About Microservices, Containers and their Underestimated Imapact on Network Performance
### Nane Kratze, University of Applied Sciences, Lubeck Germany

## Abstract
- Microservices are used to build complex, highly scalable, applications
- Docker is the main tool for containerisation 
- Look at the network impact a container can have on an architecture under high loads 

## Introduction
- Study investigates impact of Linux containers on top of hypervisor based virtual machines logically connected by an encrypted overlay network 
- HTTP and REST techniques used for decoupled communication 
- Software Defined Virtual Network used is Weave as its only open source one capable of encryption at the time of the paper 

## Findings 
- A non-negligable performance loss for data transfer rates. An additional container layer on top of a bare virtual machine reduces the performance to 80% (message size less than 100 kbytes) to 90% (for messages freater than 100 kbytes)
- Containers show a significant higher performance impact on cross-zone deployments in IaaS clouds 
- Containers have measuarable, non negligable, imapct on network performance 

## Conclusion
- Containers are stated to be lightweight but study shows containers imapct on network performance is non-neglible 
- The impact of overlay networks can be even worst 
- An SDVN solution showed a performance impact of about 30% to 70% 
- Encryption loss is minor, especially for small message sizes 
- Message sizes between components should be minimised wherever possible 
- On infrastructure, the SDVN routes should be deployed to multi core virtual machines to avoid situations where SDVN routes contend for CPU with application processes 

- Container and SDVN provide flexibility and manageability in designing horizontally scalable distirbuted cloud systems, but container based solutions should always be used with mentioned performance implications in mind 