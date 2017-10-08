# Overview 

Terraform is a technology that allows you to maintain your infrastructure as code. This enables you to keep an up-to-date, versioned, copy of your production infrastructure. It works as a cloud agnostic tool which means you can write modules of your infrastrcture for different cloud providers, decoupling you from a single specific provider. 

# Why Use?
In my use case, I have been able to use Terraform coupled with ECS (Amazon Elastic Compute Cloud Container Service) to deploy Docker images to the cloud. This has enabled a smooth deployment stream when making changes, I can simply upload a new Docker Image containing my latest changes to Docker Hub, then edit the Terraform variables to point at the new image version and run the script. Terraform then checks to see which services have changed, which will simply be the containers in my cluster who need the new image version installed, and edit my infrastructure to make these changes take effect. 

# Adoption Process

Terraform is intuitive to use, however it does suffer from the complexity of AWS, as you need to configure multiple services including security groups and IAM roles which can feel overwhelming at the beginning. However, once you overcome the initial learning process you're left with a simple, compact solution to specifying exactly what is running in your production environment. 

To get started you need to get access to AWS credentials, which consist of an access key and a secret key.

# Setting up a Terraform project 

## 1. Adding your connection credentials
The first step to using Terraform is adding your AWS connection credentials to the project.

You can add the required variables to the environment allowing you to specify access credentials without committing them to source control. This sets your cloud provider and allows you to go forward and configure infrastructure. 

#### ADD LINK

## 2. Adding Security Groups
The architecture I required involved having a Load Balancer that my ECS cluster sat behind. This would allow incoming traffic to be routed to the cluster, and outgoing traffic from the cluster to be routed back to the client. 

To do this you need to add Security Groups that allow the Load Balancer to accept inbound traffic, send outbound traffic and communicate with the ECS cluster. 

#### ADD LINK

In a more stringent configuration you should look at confining the allowed communication ports more stringently. 

## 3. Adding IAM roles 
With the defined infrastructure you then need to have IAM roles configured that allow your services to have the correct privileges to communicate with each other. 

#### ADD LINK

## 4. Configuring the ECS Cluster
#### continue. 
#### add links at each point to code base examples.