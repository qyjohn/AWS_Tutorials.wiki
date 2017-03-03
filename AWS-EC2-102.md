Covering different storage options such as EBS volumes, instance-store volumes, and S3. We will also talk about RAID, NFS, EFS, distributed file systems, and benchmark tools. 

**(1) Instance Store Volumes**

If we look at the metrics of the different instance types, we notice that some instance types have "SSD Storage" while some other instance types have "EBS Only". Here the "SSD Storage" refers to the instance-store volumes, which are also called ephemeral volumes. An EC2 instance might have more than one instance-store volumes, depending on the instance type. The storage is located on disks that are physically attached to the host computer. Instance store volumes are ideal for temporary storage of information that changes frequently, such as buffers, caches, scratch data, and other temporary content.

* [EC2 Instance Types](https://aws.amazon.com/ec2/instance-types/)
* [Amazon EC2 Instance Store](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/InstanceStorage.html)

In the EC2 Console, launch an EC2 instance with Ubuntu 16.04 AMI, and m3.xlarge as the instance type. In "Step 2: Choose an Instance Type" you will notice that the m3.xlarge instance type has 2 x 40 (SSD) instance store volumes. In "Step 4: Add Storage" you will notice that the two instance store volumes are mapped to /dev/sdb and /dev/sdc respectively. You can certainly change these mappings, but we recommend that you don't. It is important to note that instance store volumes are available to your EC2 instance only when you specify them when you launch the EC2 instance. You can't launch an EC2 instance and then add the instance store volumes later. 

When the EC2 instance is up and running, SSH into the instance and look at the block devices available. "xvda" refers to your root EBS volume /dev/xvda, which is 8 GB. The root EBS volume has one partition /dev/xvda1, which is mounted to mounting point / on the operating system. "xvdb" refers to the first instance store volume /dev/xvdb, which is mounted to mounting point /mnt. "xvdc" refers to the second instance store volume /dev/xvdc, which is not mounted to the operating system.

~~~~
$ lsblk
NAME    MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
xvda    202:0    0    8G  0 disk 
└─xvda1 202:1    0    8G  0 part /
xvdb    202:16   0 37.5G  0 disk /mnt
xvdc    202:32   0 37.5G  0 disk 
~~~~

You might ask:"Aren't the instance store volumes supposed to be 40 GB each? Why I only see 37.5G in the output?" Let's add a "-b" option to the lsblk command, which shows the size of the volumes in bytes. 

~~~~
$ lsblk -b
NAME    MAJ:MIN RM        SIZE RO TYPE MOUNTPOINT
xvda    202:0    0  8589934592  0 disk 
└─xvda1 202:1    0  8581692416  0 part /
xvdb    202:16   0 40256929792  0 disk /mnt
xvdc    202:32   0 40256929792  0 disk 
~~~~

At this point you should know that 40256929792 / (1024 x 1024 x 1024) = 37.49. That's why you see 37.5G in the previous output. Also, you should know that 8589934592 / (1024 x 1024 x 1024) = 8, and that's why you see 8G for the root EBS volume in the previous output.

In Linux operating system, all devices have a (major, minor) number pair. The major number identifies the driver to be used for the device (e.g. hard disks, input/output devices etc...) while the minor number identifies the specific device (i.e. tells which bus the device is connected to). Going into how these numbers come from can be quite complicated, but you can take a look at your /proc/devices to get some general ideas. As you can see, 202 refers to "xvd" in /proc/devices.

~~~~
$ more /proc/devices 
Character devices:
  1 mem
  4 /dev/vc/0
  4 tty
  4 ttyS
  5 /dev/tty
  5 /dev/console
  5 /dev/ptmx
  5 ttyprintk
  7 vcs
 10 misc
 13 input
 21 sg
 29 fb
 89 i2c
 99 ppdev
108 ppp
128 ptm
136 pts
180 usb
189 usb_device
249 bsg
250 watchdog
251 rtc
252 dimmctl
253 ndctl
254 tpm

Block devices:
  1 ramdisk
  2 fd
259 blkext
  7 loop
  8 sd
  9 md
 11 sr
 65 sd
 66 sd
 67 sd
 68 sd
 69 sd
 70 sd
 71 sd
128 sd
129 sd
130 sd
131 sd
132 sd
133 sd
134 sd
135 sd
202 xvd
252 device-mapper
253 virtblk
254 mdp
~~~~

**(2) Observing Disk I/O**

In Linux, people usually observe disk I/O activities using iostat, which is included in the sysstat package.

~~~~
$ sudo apt-get install sysstat
$ iostat 
Linux 4.4.0-64-generic (ip-172-31-12-86) 	03/03/2017 	_x86_64_	(4 CPU)

avg-cpu:  %user   %nice %system %iowait  %steal   %idle
           0.04    0.00    0.05    0.07    0.09   99.74

Device:            tps    kB_read/s    kB_wrtn/s    kB_read    kB_wrtn
xvda              1.61        41.52        26.73     242196     155912
xvdb              0.08         0.95         0.01       5569         40
xvdc              0.06         0.75         0.00       4380          0
~~~~

The CPU status line has the following columns:

* %user: The percentage of CPU utilization that occurred while executing at the user level (this is the application usage).
* %nice: The percentage of CPU utilization that occurred while executing at the user level with nice priority.
* %system: The percentage of CPU utilization that occurred while executing at the system level (kernel).
* %iowait: The percentage of time that the CPU or CPUs were idle during which the system had an outstanding disk I/O request.
* %steal: The percentage of time spent in involuntary wait by the virtual CPU or CPUs while the hypervisor was servicing another virtual processor.
* %idle: The percentage of time that the CPU or CPUs were idle and the systems did not have an outstanding disk I/O request.

The xvda line shows the disk I/O activities for the root EBS volume. On average there are 1.61 transactions per second (tps). Since the operating system is booted, there have been 242196 KB read from /dev/xvda and 155912 KB written to /dev/xvda, resulting in 41.52 KB/s for reads and 26.73 KB/s for writes.

So, how is the KB/s data calculated?

~~~~
$ uptime
 02:04:26 up  1:37,  2 users,  load average: 0.00, 0.00, 0.00
~~~~

As you can see, the operating system has been up and running for 1 hour and 37 minutes, which is approximately 5820 seconds. For reads, 242196 / 5820 = 41.61 KB/s; for writes, 155912 / 5820 = 26.80 KB/s. These numbers are pretty close to the above-mentioned iostat output.

IOBench

When you have two instance-store volumes of the same size, you can create a RAID0 disk array that is twice as big. The benefit of using RAID0 is that when you perform disk I/O the I/O can be done on two disks in parallel, which significantly improves disk I/O performance. 