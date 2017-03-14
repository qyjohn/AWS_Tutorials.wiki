This section covers the various shared storage options such as NFS, EFS, distributed file system.

**(1) NFS**

Network File System ([NFS](https://en.wikipedia.org/wiki/Network_File_System)) is a distributed file system protocol originally developed by Sun Microsystems in 1984, allowing a user on a client computer to access files over a computer network much like local storage is accessed. It is a highly matured technology. Most of the system administrators with a Unix/Linux background are quite familiar with it.

In this exercise, we will learn how to setup NFS on Ubuntu 16.04. The experiment setup includes an EC2 instance running the NFS server, and two EC2 instances as NFS clients. 

* STEP 1 - Launch an EC2 instance with Ubuntu 16.04, with an additional EBS volume as the NFS server.

Install the necessary software to run the NFS server.

~~~~
$ sudo apt-get update;
$ sudo apt-get install nfs-kernel-server
~~~~

Format the second EBS volume with Ext4 and mount it as /nfs_share.

~~~~
$ lsblk
NAME    MAJ:MIN RM SIZE RO TYPE MOUNTPOINT
xvda    202:0    0   8G  0 disk 
└─xvda1 202:1    0   8G  0 part /
xvdb    202:16   0  50G  0 disk 

$ sudo mkfs.ext4 /dev/xvdb
$ sudo mkdir /nfs_share
$ sudo mount /dev/xvdb /nfs_share

$ lsblk
NAME    MAJ:MIN RM SIZE RO TYPE MOUNTPOINT
xvda    202:0    0   8G  0 disk 
└─xvda1 202:1    0   8G  0 part /
xvdb    202:16   0  50G  0 disk /nfs_share

$ df -h
Filesystem      Size  Used Avail Use% Mounted on
udev            489M     0  489M   0% /dev
tmpfs           100M  3.1M   96M   4% /run
/dev/xvda1      7.8G  978M  6.4G  14% /
tmpfs           496M     0  496M   0% /dev/shm
tmpfs           5.0M     0  5.0M   0% /run/lock
tmpfs           496M     0  496M   0% /sys/fs/cgroup
tmpfs           100M     0  100M   0% /run/user/1000
/dev/xvdb        50G   52M   47G   1% /nfs_share

$ cd /nfs_share
$ mkdir test
$ sudo chown -R ubuntu:ubuntu test
$ ls 
lost+found  test
~~~~

Edit /etc/exportfs (with sudo) using your favorite editor and add the following line to the file. It should be noted that 172.31.0.0.0/16 is the CIDR range of your VPC. If the CIDR range of your VPC is different, please use the actual value. Here we are exporting the /nfs_share folder so that any EC2 instances in your VPC can use it.

~~~~
/nfs_share 172.31.0.0/16(rw,fsid=0,insecure,no_subtree_check,async)
~~~~

Restart the NFS server with the following command:

~~~~
$ sudo service nfs-kernel-server restart
~~~~

You can use the showmount command to view the NFS export:

~~~~
$ showmount -e localhost
Export list for localhost:
/nfs_share 172.31.0.0/16
~~~~

Now we will try to mount the NFS shared folder to another mounting point on the same EC2 instance. Please replace 172.31.13.51 with the real private IP address of your NFS server. As you can see, under /nfs_mount you see the same content as in /nfs_share. This proves that the NFS server is working.

~~~~
$ sudo mkdir /nfs_mount
$ sudo mount 172.31.13.15:/nfs_share /nfs_mount
$ cd /nfs_mount
$ ls
lost+found  test

$ df -h 
Filesystem               Size  Used Avail Use% Mounted on
udev                     489M     0  489M   0% /dev
tmpfs                    100M  3.1M   96M   4% /run
/dev/xvda1               7.8G  978M  6.4G  14% /
tmpfs                    496M     0  496M   0% /dev/shm
tmpfs                    5.0M     0  5.0M   0% /run/lock
tmpfs                    496M     0  496M   0% /sys/fs/cgroup
tmpfs                    100M     0  100M   0% /run/user/1000
/dev/xvdb                 50G   52M   47G   1% /nfs_share
172.31.13.51:/nfs_share   50G   52M   47G   1% /nfs_mount
~~~~

* STEP 1 - Launch two EC2 instance with Ubuntu 16.04 as the NFS client

Now we launch two more EC2 instances acting as the NFS client. SSH into these EC2 instances and run the following commands to mount the NFS shared folder.  As you can see, under /nfs_mount you see the same content as in /nfs_share. This proves that the NFS server is working.

~~~~
$ sudo apt-get update
$ sudo apt-get install nfs-common
$ sudo mkdir /nfs_mount
$ sudo mount 172.31.13.51:/nfs_share /nfs_mount

$ cd /nfs_mount/
$ ls
lost+found  test
~~~~

At this point, you should try to use the dd command to read from a big file, and write to a big file, over the NFS connection, to see how the performance is. Compare the test results with the performance of the reading/writing from/to the same local folder (/nfs_share) on the NFS server. Also, change the instance types for the NFS server and the NFS client to understand the performance impacts of different instance types. 

**(2) EFS**

**(3) Distributed File System**

