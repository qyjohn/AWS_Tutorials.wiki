## Executive Summary

In this tutorial, we cover the steps to set up a LAMP (Linux + Apache + MySQL + PHP) development environment on Amazon EC2, with Ubuntu 18.04 as the selected Linux distribution.

## (1) Launch an EC2 instance with Ubuntu 18.04

* If you do not have a key pair yet, you will need to create a key pair first. Make sure that you download the private key when you create the key pair. Save the private key to a directory that you remember. You will need it throughout this tutorial. (Documentation: [Create Key Pair](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-key-pairs.html))

* Launch an EC2 instance with the "Ubuntu Server 18.04 LTS (HVM), SSD Volume Type" AMI and t2.micro as the instance type. You can use the default settings in subsequent steps. You can optionally add a Name tag to the EC2 instance (give the EC2 instance a name) in Step 5. In the "Select an existing key pair or create a new key pair" step, chose an existing key pair and use the key pair you created at the beginning of this tutorial. (Documentation: [Launch EC2 Instance](https://docs.aws.amazon.com/quickstarts/latest/vmlaunch/step-1-launch-instance.html))

## (2) SSH into the EC2 instance

* In the EC2 Console, obtain the public IP address of your newly launched EC2 instance. If you are using a Mac, or any Linux distribution, you can open a terminal and SSH into the EC2 instance using the following command. You will need to use the correct path for your private key (*.pem) in the command. More details can be found in this AWS documentation [Connecting to Your Linux Instance Using SSH](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AccessingInstancesLinux.html).

~~~~
ssh -i keypair.pem ubuntu@<public ip address>
~~~~

* If you are using Windows, you will need to download an install an SSH client. The steps are described in this AWS documentation [Connecting to Your Linux Instance from Windows Using PuTTY](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/putty.html).

## (3) Setup Apache, MySQL and PHP

## (4) Understanding VPC Networking

## (5) Your first PHP code

## (6) Apache Logs

## (7) Load Balancing

## (8) Auto Scaling

## (9) RDS MySQL Basics

## (10) ElastiCache Memcached Basics



