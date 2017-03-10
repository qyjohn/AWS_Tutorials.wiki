This section covers the EBS volumes on your EC2 instances. We introduce shared file systems such as NFS and the EFS service. We also cover some basics on distributed file systems such as MooseFS and GlusterFS.

**(1) EBS Volume**

As discussed in [[AWS EC2 102]], instance-store volumes provides temporal storage for application, which will be lost after a stop / start operation, or when the EC2 instance is terminated. If you want your data to be persistent after stop / start operations, or after the EC2 instance is terminated, you will need to use the Elastic Block Store (EBS). EBS provides persistent block storage volumes for use with EC2 instances. Each EBS volume is automatically replicated within its Availability Zone to protect you from component failure, offering high availability and durability.

EBS volumes persist independently from the running life of an EC2 instance. After a volume is attached to an instance, you can use it like any other physical hard drive. 

Please read the following AWS documentation to understand the basic concepts related to EBS, as well as how to use EBS volumes:

* [Amazon EBS Volumes](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EBSVolumes.html)