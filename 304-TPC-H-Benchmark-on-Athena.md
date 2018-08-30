**(1) Download and Install**

Visit the [TPC website](http://www.tpc.org/tpc_documents_current_versions/current_specifications.asp) to download the TPC-H benchmark tool. You will get an email message with instructions to download a zip file.

Launch an EC2 instance with Amazon Linux. Install gcc and make:

~~~~
sudo yum install gcc make
~~~~

Unzip the zip file, then go into this particular folder **dbgen**. Create a Makefile from the template.

~~~~
cp makefile.suite makefile
~~~~

Edit the above-mentioned **makefile**, with the following changes:

~~~~
CC = gcc
DATABASE = ORACLE
MACHINE = LINUX
WORKLOAD = TPCH
~~~~

Compile the utility:

~~~~
make
~~~~

**(2) Data Generation**

In the above-mentioned **dbgen** folder, run the following command to generate test data. Here 1 means generating 1 GB of test data. If you want to generate 1 TB data, use 1024 instead of 1. (Of course you need to have sufficient storage space on the EC2 instance. We recommend that you do this on an i2.8xlarge instance with 8x800 GB instance-store volumes. Create a RAID0 device out of the 8 instance-store volumes to do the work.)

~~~~
./dbgen -vf -s 1
~~~~

After a while, you should have the following data files in the same folder:

~~~~
2018-08-29 22:39:11   24346144 customer.tbl
2018-08-29 22:39:19  759863287 lineitem.tbl
2018-08-29 22:39:32       2224 nation.tbl
2018-08-29 22:39:39  171952161 orders.tbl
2018-08-29 22:40:21   24135125 part.tbl
2018-08-29 22:40:02  118984616 partsupp.tbl
2018-08-29 22:40:31        389 region.tbl
2018-08-29 22:40:38    1409184 supplier.tbl
~~~~

Use the following script (upload.sh) to upload these files to your S3 bucket:

~~~~
#!/bin/bash
aws s3 cp $1.tbl s3://<your-bucket-name>/$1/$1.tbl
~~~~

For example:

~~~~
chmod +x upload.sh
./upload.sh customer
./upload.sh lineitem
~~~~

**(3) Table Creation**

In Athena, use the following queries to create the necessary tables:

~~~~
CREATE EXTERNAL TABLE PART 
(P_PARTKEY INT, P_NAME VARCHAR(55), P_MFGR VARCHAR(25), P_BRAND VARCHAR(10), P_TYPE VARCHAR(25), P_SIZE INT, P_CONTAINER VARCHAR(10), P_RETAILPRICE DECIMAL, P_COMMENT VARCHAR(23)) 
ROW FORMAT DELIMITED FIELDS TERMINATED BY '|' 
LOCATION 's3://<your-bucket-name>/part/';

CREATE EXTERNAL TABLE SUPPLIER 
(S_SUPPKEY INT, S_NAME CHAR(25), S_ADDRESS VARCHAR(40), S_NATIONKEY BIGINT, S_PHONE CHAR(15), S_ACCTBAL DECIMAL, S_COMMENT VARCHAR(101)) 
ROW FORMAT DELIMITED FIELDS TERMINATED BY '|' 
LOCATION 's3://<your-bucket-name>/supplier/';

CREATE EXTERNAL TABLE PARTSUPP 
(PS_PARTKEY BIGINT, PS_SUPPKEY BIGINT, PS_AVAILQTY INT, PS_SUPPLYCOST DECIMAL, PS_COMMENT VARCHAR(199))
ROW FORMAT DELIMITED FIELDS TERMINATED BY '|'
LOCATION 's3://<your-bucket-name>/partsupp/';

CREATE EXTERNAL TABLE CUSTOMER 
(C_CUSTKEY INT, C_NAME VARCHAR(25), C_ADDRESS VARCHAR(40), C_NATIONKEY BIGINT, C_PHONE CHAR(15), C_ACCTBAL DECIMAL, C_MKTSEGMENT CHAR(10), C_COMMENT VARCHAR(117))
ROW FORMAT DELIMITED FIELDS TERMINATED BY '|'
LOCATION 's3://<your-bucket-name>/customer/';

CREATE EXTERNAL TABLE ORDERS
(O_ORDERKEY INT, O_CUSTKEY BIGINT, O_ORDERSTATUS CHAR(1), O_TOTALPRICE DECIMAL, O_ORDERDATE DATE, O_ORDERPRIORITY CHAR(15), O_CLERK CHAR(15), O_SHIPPRIORITY INT, O_COMMENT VARCHAR(79))
ROW FORMAT DELIMITED FIELDS TERMINATED BY '|'
LOCATION 's3://<your-bucket-name>/orders/';

CREATE EXTERNAL TABLE LINEITEM 
(L_ORDERKEY BIGINT, L_PARTKEY BIGINT, L_SUPPKEY BIGINT, L_LINENUMBER INT, L_QUANTITY DECIMAL, L_EXTENDEDPRICE DECIMAL, L_DISCOUNT DECIMAL, L_TAX DECIMAL, L_RETURNFLAG CHAR(1), L_LINESTATUS CHAR(1), L_SHIPDATE DATE, L_COMMITDATE DATE, L_RECEIPTDATE DATE, L_SHIPINSTRUCT CHAR(25), L_SHIPMODE CHAR(10), L_COMMENT	 VARCHAR(44))
ROW FORMAT DELIMITED FIELDS TERMINATED BY '|'
LOCATION 's3://<your-bucket-name>/lineitem/';

CREATE EXTERNAL TABLE NATION
(N_NATIONKEY INT, N_NAME CHAR(25), N_REGIONKEY BIGINT, N_COMMENT VARCHAR(152))
ROW FORMAT DELIMITED FIELDS TERMINATED BY '|'
LOCATION 's3://<your-bucket-name>/nation/';

CREATE EXTERNAL TABLE REGION
(R_REGIONKEY INT, R_NAME CHAR(25), R_COMMENT VARCHAR(152))
ROW FORMAT DELIMITED FIELDS TERMINATED BY '|'
LOCATION 's3://<your-bucket-name>/region/';
~~~~

**(4) Queries**

Query 1

~~~~
select
l_returnflag,
l_linestatus,
sum(l_quantity) as sum_qty,
sum(l_extendedprice) as sum_base_price,
sum(l_extendedprice*(1-l_discount)) as sum_disc_price,
sum(l_extendedprice*(1-l_discount)*(1+l_tax)) as sum_charge,
avg(l_quantity) as avg_qty,
avg(l_extendedprice) as avg_price,
avg(l_discount) as avg_disc,
count(*) as count_order
from
lineitem
where
l_shipdate <= date '1998-12-01' - interval '90' day
group by
l_returnflag,
l_linestatus
order by
l_returnflag,
l_linestatus;
~~~~

Query 2:

~~~~
select
s_acctbal,
s_name,
n_name,
p_partkey,
p_mfgr,
s_address,
s_phone,
s_comment
from
part,
supplier,
partsupp,
nation,
region
where
p_partkey = ps_partkey
and s_suppkey = ps_suppkey
and p_size = 15
and p_type like '%BRASS'
and s_nationkey = n_nationkey
and n_regionkey = r_regionkey
and r_name = 'EUROPE'
and ps_supplycost = (
select
min(ps_supplycost)
from
partsupp, supplier,
nation, region
where
p_partkey = ps_partkey
and s_suppkey = ps_suppkey
and s_nationkey = n_nationkey
and n_regionkey = r_regionkey
and r_name = 'EUROPE'
)
order by
s_acctbal desc,
n_name,
s_name,
p_partkey;
~~~~

Query 3:

~~~~
SELECT  L_ORDERKEY, SUM(L_EXTENDEDPRICE*(1-L_DISCOUNT)) AS REVENUE, O_ORDERDATE, O_SHIPPRIORITY
FROM CUSTOMER, ORDERS, LINEITEM
WHERE C_MKTSEGMENT = 'BUILDING' AND C_CUSTKEY = O_CUSTKEY AND L_ORDERKEY = O_ORDERKEY AND
 O_ORDERDATE < date '1995-03-15' AND L_SHIPDATE > date '1995-03-15'
GROUP BY L_ORDERKEY, O_ORDERDATE, O_SHIPPRIORITY
ORDER BY REVENUE DESC, O_ORDERDATE;
~~~~
