1. Create a new VPC


2. Create the 1st private hosted zone for the VPC. The domain name is example.net. Use the following bash script to generate the A records. In Route53 Console, use "Imported Zone File" to import the generated records.

~~~~
#!/bin/bash
for i in `seq 0 2`; do 
    for j in `seq 0 255`; do
	echo "ip-192-168-$i-$j.example.net	3600	A	192.168.$i.$j"
    done
done
~~~~

3. Create the 2nd private hosted zone for the VPC. The domain name is in-addr.appr. In Route53 Console, use "Imported Zone File" to import the generated records.

~~~~
#!/bin/bash
for i in `seq 0 2`; do 
    for j in `seq 0 255`; do
	echo "$j.$i.168.192.in-addr.arpa.	3600	PTR	ip-192-168-$i-$j.example.net."
    done
done
~~~~
