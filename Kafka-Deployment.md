# Kafka Deployment

The Kafka Deployment package allows for a multi-node kafka cluster to be deployed making use of Terraform.

## Out of the Box Behaviour

When you run the Terraform scripts to deploy the infrastructure to AWS you get:

- 1 Zookeeper node
- 2 Kafka Brokers

This means the framework can handle a fully distributed Kafka Cluster.

## How to Run Out of the Box Setup

- To run the out of the box setup you will require an AWS account.
- Terraform must be installed and on the PATH of the cmd
    - https://www.terraform.io/downloads.html
- You must have created a key pair for SSH connectivity to the EC2 instances
    - https://console.aws.amazon.com/ec2/
    - You must store the private key locally on the machine for Terraform to use it to configure the ec2 instances

Once you have completed these initial setup steps you are ready to run the project.

### To Run

From within the Kafka Infrastructure project.

1. Run: terraform init
2. Create a secret.tfvars file. This should include any variables needed, see variables.tf for what is expected. (format: key = "key_value")
3. In the current directory: terraform plan (params) -var-file="secret.tfvars"
4. terraform apply (params) -var-file="secret.tfvars"

An example secret.tfvars:

```terraform
access_key = "aws access key"
secret_key = "aws secret key"
ec2_key_pair_name = "the key pair name created in ec2 console"
ec2_secret_key_file_path = "the secret .pem file of the key pair"
```

### To Destroy

1. In the current directory: terraform plan -destroy (params) -var-file="secret.tfvars"
2. terraform destroy (params) -var-file="secret.tfvars"

## How to Extend Out of the Box Setup

If you wish to change the Kafka or Zookeeper configurations you can edit the respective kafka_server_properties.tpl file and the zookeeper_server_properties.tpl file.

Adding a new Kafka Broker is a more complex task currently.

- To begin, create a new EC2 instance for which we can install Kafka.

```terraform
# Kafka Broker
resource "aws_instance" "kafka-broker-new" {
    # 16.04 LTS, amd64, hvm:ebs-ssd 
    ami = "ami-c1167eb8"
    instance_type = "t2.micro"
    vpc_security_group_ids = [
        "${aws_security_group.ec2-ssh.id}",
        "${aws_security_group.ec2-incoming-traffic.id}", 
        "${aws_security_group.ec2-outgoing-traffic.id}"]

    key_name = "${var.ec2_key_pair_name}"

    tags {
        Name = "Kafka-Broker-new"
    }
}
```

- Assign it a public elastic IP so we can talk to it.

```terraform
# Public IP of Kafka Broker New EC2 instance
resource "aws_eip" "kafka-broker-new-public-ip" {
  instance = "${aws_instance.kafka-broker-new.id}"
}
```

- We are now in a position to configure this instance to point out our existing Zookeeper node.
- To do this we need to give it a unique configuration file so it can identify itself and join the cluster.

```terraform
# Setup Kafka Broker New
data "template_file" "kafka-broker-new-config" {
    template = "${file("./kafka_configuration/kafka_server_properties.tpl")}"
    vars {
        broker_id = "new id"
        kafka_public_ip = "${aws_eip.kafka-broker-new-public-ip.public_ip}"
        kafka_port = "${var.kafka_port}"
        zookeeper_connection_url = "${aws_eip.zookeeper-public-ip.public_ip}:${var.zookeeper-port}"
    }
}
```

- We then need to install kafka and run it on the new machine.

```terraform
# Setup Kafka Broker New machine
resource "null_resource" "kafka-broker-new-configure" {

    # Trigger when Zookeeper instance changes
    triggers {
        kafka_id = "${null_resource.zookeeper-configure.id}"
    }

    # Upload our unique configuration file
    provisioner "file" {
        content = "${data.template_file.kafka-broker-new-config.rendered}"
        destination = "~/kafka_server_properties.txt"
        
        connection {
            type = "ssh"
            timeout = "5m"
            user = "ubuntu"
            private_key = "${file(var.ec2_secret_key_file_path)}"
            host = "${aws_eip.kafka-broker-new-public-ip.public_ip}"
        }
    }

    provisioner "remote-exec" {
        inline = [
            "sudo apt-get -q -y update",
            "sudo apt-get -q -y install default-jre",
            "wget http://mirrors.ukfast.co.uk/sites/ftp.apache.org/kafka/1.0.0/kafka_2.11-1.0.0.tgz",
            "tar -xzf kafka_2.11-1.0.0.tgz",
            "export KAFKA_HEAP_OPTS=\"-Xmx500M -Xmx500M\"",
            "echo 'Starting Kafka'",
            "nohup kafka_2.11-1.0.0/bin/kafka-server-start.sh ~/kafka_server_properties.txt > ~/kafka-logs &",
            "sleep 5s",
            "echo 'Complete Setup'"
        ]
        
        connection {
            type = "ssh"
            timeout = "5m"
            user = "ubuntu"
            private_key = "${file(var.ec2_secret_key_file_path)}"
            host = "${aws_eip.kafka-broker-new-public-ip.public_ip}"
        }
    }
}
```

- From this point you have a new running instance in your Kafka cluster. If you want to know it's public IP so you can start sending messages to it, you can add the following output property from terraform.

```terraform
output "kafka-broker-new-public-ip" {
  value  = "${aws_eip.kafka-broker-new-public-ip.public_ip}"
}
```

Hopefully this shown how you can extend the original configuration for deploying Kafka. This particular project does not need ot be ran if you already have a Kafka configuration running, however this can be used to deploy a new cluster if you require it.