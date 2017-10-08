![alt text](https://hyzxph.media.zestyio.com/Terraform_VerticalLogo_FullColor.B1rgyCrag.svg)

# Overview 

[Terraform Project](https://github.com/Guardian-Development/NewcastleUniversityDissertation/tree/master/TerraformInfrastructure)

Terraform is a technology that allows you to maintain your infrastructure as code. This enables you to keep an up-to-date, versioned, copy of your production infrastructure. It works as a cloud agnostic tool which means you can write modules of your infrastrcture for different cloud providers, decoupling you from a single specific provider. 

# Why Use?
In my use case, I have been able to use Terraform coupled with ECS (Amazon Elastic Compute Cloud Container Service) to deploy Docker images to the cloud. This has enabled a smooth deployment stream when making changes, I can simply upload a new Docker Image containing my latest changes to Docker Hub, then edit the Terraform variables to point at the new image version and run the script. Terraform then checks to see which services have changed, which will simply be the containers in my cluster who need the new image version installed, and edit my infrastructure to make these changes take effect. 

# Adoption Process

Terraform is intuitive to use, however it does suffer from the complexity of AWS, as you need to configure multiple services including security groups and IAM roles which can feel overwhelming at the beginning. However, once you overcome the initial learning process you're left with a simple, compact solution to specifying exactly what is running in your production environment. 

To get started you need to get access to AWS credentials, which consist of an access key and a secret key.

# Setting up a Terraform project 

## 1. Adding your connection credentials
The first step to using Terraform is adding your AWS connection credentials to the project.

[Credentials](https://github.com/Guardian-Development/NewcastleUniversityDissertation/blob/master/TerraformInfrastructure/provider.tf)

You can add the required variables to the environment allowing you to specify access credentials without committing them to source control. This sets your cloud provider and allows you to go forward and configure infrastructure.

## 2. Adding Security Groups
The architecture I required involved having a Load Balancer that my ECS cluster sat behind. This would allow incoming traffic to be routed to the cluster, and outgoing traffic from the cluster to be routed back to the client. 

To do this you need to add Security Groups that allow the Load Balancer to accept inbound traffic, send outbound traffic and communicate with the ECS cluster. 

[Security Groups](https://github.com/Guardian-Development/NewcastleUniversityDissertation/blob/master/TerraformInfrastructure/security-groups.tf)

In a more stringent configuration you should look at confining the allowed communication ports more stringently. 

## 3. Adding IAM roles 
With the defined infrastructure you then need to have IAM roles configured that allow your services to have the correct privileges to communicate with each other.

[IAM Roles](https://github.com/Guardian-Development/NewcastleUniversityDissertation/blob/master/TerraformInfrastructure/iam-roles.tf)

## 4. Configuring the ECS Cluster
Once we have Security groups and IAM roles configured we can then create our ECS cluter with a linked public facing load balancer. To do this we first need the cluster itself, which will need a corresponding launch configuration. The launch configuration needs to be given the appropriate security groups to allow communication with the cluster and allow outbound traffic. we then assign the launch configuration an autoscaling group that specifies the amount of machines within the cluster. This is associsated with our load balancer. To create the load balancer we specify all the security groups created, as it is the crux of our configuration, and then allow it to route traffic over http from port 80 to port 9000 of the autoscaling group the cluster runs on. 

Once we have the cluster with traffic able to be routed to and from it, we can create the task and service to run our docker image. A task is just the ECS term for the docker image configuration we wish to run. We specify this in a template file that can be referenced by the created task. 

[Task for Docker container](https://github.com/Guardian-Development/NewcastleUniversityDissertation/blob/master/TerraformInfrastructuret/task-definition/client-service-task.tpl)

The final step is to create the ECS service which is what actually runs on the cluster and is associated with the task. With the service we also specify how many instances we wish to run and the load balancer we should forward traffic to. When we specify the load balancer we map the traffic from the containers port our application is listening on.

[ECS Cluser](https://github.com/Guardian-Development/NewcastleUniversityDissertation/blob/master/TerraformInfrastructure/ecs.tf)

# What have we acheived? 
With the current configuration I have acheived the ability to immediatly deploy changes to production and see the result. This has already helped me catch bugs to do with serving files in Release mode.
