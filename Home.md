This is a set of hands-on lab tutorials on how to get started with the various AWS services from ground zero. Here we assume that you do not have any experiences with AWS before. The goal of these tutorials is to make you an experienced AWS user, with the capability of (1) programmatically interact with the various AWS services using bash scripts, Python, Java, PHP; and (2) building large-scale batch processing and web applications on AWS.

[[AWS EC2 101]]

Setting up EC2 instances with SSH and RDP access. Using the AWS CLI, with a little bit on AWS credentials and IAM Roles. Getting started on AWS SDK for Python (boto3) and AWS SDK for Java.

[[AWS EC2 102]]

This section covers instance-store volumes and EBS volumes. We introduce disk I/O observation tools such as dd and iostat. We also cover how to set up a RAID0 disk array using multiple instance-store volumes. 

[[AWS EC2 103]]

This section covers shared file systems such as NFS and the EFS service. We also cover some basics on distributed file systems such as MooseFS and GlusterFS.

[[AWS S3 101]]

This section covers the basic usage of S3. You will interact with S3 using the AWS console, AWS CLI, and the AWS SDK for PHP.

[[RDS 101 (with ElastiCache)]]

This section covers the basic usage of RDS, with a focus on RDS MySQL. We will use the AWS CLI and SDK to create and terminate RDS instances. We will create users, databases, tables, records on your RDS MySQL instance using the MySQL client. We will also interact with the RDS instances using the Java (through JDBC) and PHP.

As a bonus we will also learn some basic ElastiCache (MemCached) in this section.

[[Scalable Web Application]]


