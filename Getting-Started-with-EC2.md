(1) Launch EC2 Instances

Launch EC2 instances with various AMI's, and connect to the EC2 instances via either SSH or RDP. You should at least try Amazon Linux, Ubuntu, RHEL, and Windows. Use a t2.micro instance and terminate the instance when you are done with the exercise. The main purpose of this exercise is to get yourself familiar with the following topics:

* [AWS Free Tier Offerings](https://aws.amazon.com/free/)
* [Amazon EC2 Key Pairs](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-key-pairs.html)
* [Getting Started with Amazon EC2 Linux Instances](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html)
* [Connecting to Your Linux Instance Using SSH](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AccessingInstancesLinux.html)
* [Connecting to Your Linux Instance from Windows Using PuTTY](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/putty.html)
* [Connecting to Your Windows Instance](http://docs.aws.amazon.com/AWSEC2/latest/WindowsGuide/connecting_to_windows_instance.html)

Remember to terminate your EC2 instance when you are done with each experiment.

(2) Getting Started with LAMP

First of all, we do the following experiments with Amazon Linux:

* [Installing a LAMP Web Server on Amazon Linux](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/install-LAMP.html)
* [Hosting a WordPress Blog with Amazon Linux](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/hosting-wordpress.html)
* [Configure Apache Web Server on Amazon Linux to use SSL/TLS](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/SSL-on-an-instance.html)

Then, we do the same on Ubuntu 14.04. When you finish this exercise, please do the same with Ubuntu 16.04. 

* [How To Install LAMP Stack on Ubuntu 14.04 on AWS EC2](https://franciskim.co/how-to-install-lamp-stack-on-ubuntu-14-04-on-aws-ec2/)

Remember to terminate your EC2 instance when you are done with each experiment.

(3) Understand User Data and Metadata

Now, go through the following tutorials to understand metadata and user data. Please use a t2.micro instance with an Amazon Linux AMI for this exercise.

* [Instance Metadata and User Data](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-metadata.html)
* [Running Commands on Your Linux Instance at Launch](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/user-data.html)

Remember to terminate your EC2 instance when you are done with each experiment.

(4) Using AWS CLI

Starting from this step, we will be using Ubuntu 16.04 for the majority of our experiments. Launch a t2.micro instance with Ubuntu Server 16.04 LTS AMI. SSH into the EC2 instance and do the following:

~~~~
$ sudo apt-get update
$ sudo apt-get install python-pip
$ sudo pip install awscli
$ aws --version
aws-cli/1.11.55 Python/2.7.12 Linux/4.4.0-64-generic botocore/1.5.18
~~~~

Now you have the AWS CLI on your EC2 instance. Let's try to use the AWS CLI to describe do some simple things. Please remember to replace the instance-id and AWS region id in your "aws ec2 describe-instances" command.

~~~~
$ curl http://169.254.169.254/latest/meta-data/instance-id
i-xxxxxxxxxxxxxxxxx

$ aws ec2 describe-instances --instance-ids i-xxxxxxxxxxxxxxxxx
You must specify a region. You can also configure your region by running "aws configure".

$ aws ec2 describe-instances --instance-ids i-xxxxxxxxxxxxxxxxx --region ap-southeast-2
Unable to locate credentials. You can configure credentials by running "aws configure".
You must specify a region. You can also configure your region by running "aws configure".
~~~~

As you can see, the AWS CLI needs a set of AWS credentials to work. We recommend that you read the following AWS documentations before proceeding to the next steps.

* [About Access Keys](https://aws.amazon.com/developers/access-keys/)

Now, please create a new user with the access type being "Programmatic access". In the "set permissions" step, choose "attach existing policies directly" and select "PowerUserAccess" for your exercises. Make sure to download your access keys and save it in a secure place. Remember that you do not share your access keys with anybody in any circumstances. 

Run the following command to configure AWS CLI:

~~~~
$ aws configure
$ aws ec2 describe-instances --instance-ids i-xxxxxxxxxxxxxxxxx
~~~~

Use the --debug option with the AWS CLI to understand what happens during the API call. In particular, look into the time stamps to understand how much time is spent in each step. When is the API call being sent to the EC2 service endpoint? When is the HTTP response being received by the AWS CLI? 

~~~~
$ aws ec2 describe-instances --instance-ids i-xxxxxxxxxxxxxxxxx --debug
~~~~

Read the following AWS CLI documentations, and get yourself familiar with the usage of some frequently used commands. Notice the behavior difference between a reboot and a stop/start action. Create an AMI from the running instance, then launch a new instance with the newly created AMI. 

* [AWS CLI for EC2 - Available Commands](http://docs.aws.amazon.com/cli/latest/reference/ec2/)
* [describe-instances](http://docs.aws.amazon.com/cli/latest/reference/ec2/describe-instances.html)
* [reboot-instances](http://docs.aws.amazon.com/cli/latest/reference/ec2/reboot-instances.html)
* [stop-instances](http://docs.aws.amazon.com/cli/latest/reference/ec2/stop-instances.html)
* [start-instances](http://docs.aws.amazon.com/cli/latest/reference/ec2/start-instances.html)
* [create-image](http://docs.aws.amazon.com/cli/latest/reference/ec2/create-image.html)
* [describe-images](http://docs.aws.amazon.com/cli/latest/reference/ec2/describe-images.html)
* [run-instances](http://docs.aws.amazon.com/cli/latest/reference/ec2/run-instances.html)

When you attempt to use the newly created AMI to launch a new instance, you may have noticed (through the describe-images command) that the newly created AMI does not immediately become available for use. This is because the API calls to create, modify, delete AWS resources are handled in an asynchronous way. The EC2 services endpoint returns "200 OK" immediately, while sending the API call to the background for processing. If you want to create a bash script to automate the process of creating an AMI and launching a new EC2 instance with the newly created AMI, you might want to use a loop to describe-images until the newly created AMI becomes available. This is going to be tricky, but fortunately the AWS CLI also provides a wait command:

* [wait](http://docs.aws.amazon.com/cli/latest/reference/ec2/wait/index.html)

Now, write two bash scripts to create an AMI for an EC2 instance, then launch a new EC2 instance from the newly created AMI. The bash script should be running inside the EC2 instance from which we are creating the AMI. The first bash script should use a loop of describe-images to wait for the AMI to become available. The second bash script should use the wait command to wait for the AMI to become available.

stop, start, eip, remove credential, use IAM role