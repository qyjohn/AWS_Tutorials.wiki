1. Create a new VPC with CIDR range 192.168.0.0/16. Create a DHCP option sets with a custom domain name "example.net", with AmazonProvidedDNS. Update the VPC to use the newly created DHCP option sets. Also update the VPC to enable DNS Resolution and DNS Hostnames. 

2. Create 3 subnets with CIDR ranges 192.168.0.0/24, 192.168.1.0/24 and 192.168.2.0/24. Create an Internet Gateway (IGW) and modify the route table to make the VPC public subnets. 

3. Create the 1st private hosted zone for the VPC. The domain name is example.net. Use the following bash script to generate the A records. In Route53 Console, use "Imported Zone File" to import the generated records.

~~~~
#!/bin/bash
for i in `seq 0 2`; do 
    for j in `seq 0 255`; do
	echo "ip-192-168-$i-$j.example.net	3600	A	192.168.$i.$j"
    done
done
~~~~

4. Create the 2nd private hosted zone for the VPC. The domain name is in-addr.appr. In Route53 Console, use "Imported Zone File" to import the generated records.

~~~~
#!/bin/bash
for i in `seq 0 2`; do 
    for j in `seq 0 255`; do
	echo "$j.$i.168.192.in-addr.arpa.	3600	PTR	ip-192-168-$i-$j.example.net."
    done
done
~~~~

5. At this point you should have both DNS resolution and reverse DNS resolution for your VPC. You can verify this by launching an EMR cluster into the VPC, with the following DNS lookup and reverse lookup tests.

~~~~
[hadoop@ip-192-168-2-8 ~]$ nslookup 192.168.2.8
Server:		127.0.0.1
Address:	127.0.0.1#53

8.2.168.192.in-addr.arpa	name = ip-192-168-2-8.example.net.

[hadoop@ip-192-168-2-8 ~]$ nslookup ip-192-168-2-8.example.net
Server:		127.0.0.1
Address:	127.0.0.1#53

Name:	ip-192-168-2-8.example.net
Address: 192.168.2.8
~~~~