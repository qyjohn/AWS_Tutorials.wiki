This section covers the basic usage of RDS, with a focus on RDS MySQL. We will use the AWS CLI and SDK to create and terminate RDS instances. We will create users, databases, tables, records on your RDS MySQL instance using the MySQL client. We will also interact with the RDS instances using the Java (through JDBC) and PHP.

As a bonus we will also learn some basic ElastiCache (MemCached) in this section.

**(1) MySQL Basics**

First all, launch an EC2 instance with Ubuntu 16.04 to learn some MySQL basics. When the EC2 instance is running, SSH into the EC2 instance to install MySQL server. During the installation you will be prompted for your MySQL root password. Remember the password because you will need it later.

~~~~
$ sudo apt-get update
$ sudo apt-get install mysql-server
$ sudo service mysql-server 
~~~~