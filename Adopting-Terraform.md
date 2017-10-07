# Overview 

Terraform is a technology that allows you to maintain your infrastructure as code. This enables you to keep an up-to-date, versioned, copy of your production infrastructure. It works as a cloud agnostic tool which means you can write modules of your infrastrcture for different cloud providers, decoupling you from a single specific provider. 

In my use case, I have been able to use Terraform coupled with ECS (Amazon Elastic Compute Cloud Container Service) to deploy Docker images to the cloud. This has enabled a smooth deployment stream when making changes, I can simply upload a new Docker Image containing my latest changes to Docker Hub, then edit the Terraform variables to point at the new image version and run the script. Terraform then checks to see which services have changed, which will simply be the containers in my cluster who need the new image version installed, and edit my infrastructure to make these changes take effect. 

# My Adoption Process

Terraform is intuitive to use, however it does suffer from the complexity of AWS, as I needed to configure multiple services including security groups and IAM roles which I felt overwhelmed by at the beginning to adopting infrastructure as code. However, once I overcame the initial learning process I was left with a simple, compact solution to specifying exactly what is running in my production environment. 

To get started I needed to get access to AWS credentials, which consists of an acces key and secret key.

# Setting up a Terraform project 

## 1. Adding your connection credentials
The first step to using Terraform is adding your AWS connection credentials to the project.

#### ADD LINK

In the above snippet you can see I have added variables to the environment that allow me to specify my access credentials without commiting them to source control. This now sets my cloud provider as AWS, with the region in which I want to use. 

## 2. Adding Security Groups
My architecute then required me to have a load balancer that my ECS cluster sat behind. This would allow incoming traffic to be routed to the cluster, and outgoing traffic from the cluster to be routed back to the client. 

To do this I needed to add Security Groups that would allow the load balancer to accept inbound traffic, send outbound traffic and communicate with the ECS cluster. 

#### ADD LINK

In a more stringent configuration I will look at confining the allowed communication ports for tighter security. 

## 3. Adding IAM roles 
With the defined infrastructure I then need to have IAM roles configured that allow my services to have the correct privileges to communicate with each other. 

## 4. Configuring the ECS Cluster
#### continue. 
#### add links at each point to code base examples.