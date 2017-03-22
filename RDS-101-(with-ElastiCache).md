This section covers the basic usage of RDS, with a focus on RDS MySQL. We will use the AWS CLI and SDK to create and terminate RDS instances. We will create users, databases, tables, records on your RDS MySQL instance using the MySQL client. We will also interact with the RDS instances using the Java (through JDBC) and PHP.

As a bonus we will also learn some basic ElastiCache (MemCached) in this section.

**(1) MySQL Basics**

First all, launch an EC2 instance with Ubuntu 16.04 to learn some MySQL basics. When the EC2 instance is running, SSH into the EC2 instance to install MySQL server. During the installation you will be prompted for your MySQL root password. Remember the password because you will need it later.

~~~~
$ sudo apt-get update
$ sudo apt-get install mysql-server
$ sudo service mysql start
~~~~

You can access the MySQL server using the standard MySQL client, which is installed when you install the MySQL server:

~~~~
$ mysql -u root -p
Enter password: 
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 5
Server version: 5.7.17-0ubuntu0.16.04.1 (Ubuntu)

Copyright (c) 2000, 2016, Oracle and/or its affiliates. All rights reserved.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> 
~~~~

It should be noted that all MySQL commands end with a semicolon. If the phrase does not end with a semicolon, the command will not execute. MySQL command lines are not case sensitive. To make it easier to read, MySQL commands are usually written in uppercase and databases, tables, usernames, or text are in lowercase to make them easier to distinguish. 

You can quickly check what databases are available by typing:

~~~~
mysql> SHOW DATABASES;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mysql              |
| performance_schema |
| sys                |
+--------------------+
4 rows in set (0.01 sec)
~~~~

Now we create a new database with CREATE DATABASE:

~~~~
mysql> CREATE DATABASE test_db;
Query OK, 1 row affected (0.00 sec)

mysql> SHOW DATABASES;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mysql              |
| performance_schema |
| sys                |
| test_db            |
+--------------------+
5 rows in set (0.00 sec)
~~~~

Then we delete the newly created database with DROP DATABASE:

~~~~
mysql> DROP DATABASE test_db;
Query OK, 0 rows affected (0.00 sec)

mysql> SHOW DATABASES;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mysql              |
| performance_schema |
| sys                |
+--------------------+
4 rows in set (0.00 sec)
~~~~

When you need access a database, you need to USE it. You can use SHOW TABLES to display the tables in a database - a database can contain many tables.

~~~~
mysql> CREATE DATABASE test;
Query OK, 1 row affected (0.00 sec)

mysql> USE test;
Database changed
mysql> SHOW TABLES;
Empty set (0.00 sec)
~~~~

Now we create a table with CREATE TABLE, and display the table structure with DESCRIBE TABLE:

~~~~
mysql> CREATE TABLE users (id INT, name VARCHAR(50));
Query OK, 0 rows affected (0.02 sec)

mysql> SHOW TABLES;
+----------------+
| Tables_in_test |
+----------------+
| users          |
+----------------+
1 row in set (0.00 sec)

mysql> DESCRIBE users;
+-------+-------------+------+-----+---------+-------+
| Field | Type        | Null | Key | Default | Extra |
+-------+-------------+------+-----+---------+-------+
| id    | int(11)     | YES  |     | NULL    |       |
| name  | varchar(50) | YES  |     | NULL    |       |
+-------+-------------+------+-----+---------+-------+
2 rows in set (0.00 sec)
~~~~

Use INSERT INTO to write new records into your table, and SELECT to retrieve data from your table:

~~~~
mysql> INSERT INTO users (id, name) VALUES (1, "Johnny");
Query OK, 1 row affected (0.00 sec)

mysql> INSERT INTO users (id, name) VALUES (2, "Danny");
Query OK, 1 row affected (0.03 sec)

mysql> INSERT INTO users (id, name) VALUES (3, "Sissy");
Query OK, 1 row affected (0.01 sec)

mysql> SELECT * FROM users;
+------+--------+
| id   | name   |
+------+--------+
|    1 | Johnny |
|    2 | Danny  |
|    3 | Sissy  |
+------+--------+
3 rows in set (0.00 sec)
~~~~

Use UPDATE to modify records in your table:

~~~~
mysql> UPDATE users SET name='Jacky' WHERE id=2;
Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

mysql> UPDATE users SET id=5 WHERE name='Sissy';
Query OK, 1 row affected (0.02 sec)
Rows matched: 1  Changed: 1  Warnings: 0

mysql> SELECT * FROM users;
+------+--------+
| id   | name   |
+------+--------+
|    1 | Johnny |
|    2 | Jacky  |
|    5 | Sissy  |
+------+--------+
3 rows in set (0.00 sec)
~~~~

Use DELETE FROM to delete records in your table:

~~~~
mysql> DELETE FROM users WHERE id=5;
Query OK, 1 row affected (0.00 sec)

mysql> DELETE FROM users WHERE name='Johnny';
Query OK, 1 row affected (0.00 sec)

mysql> SELECT * FROM users;
+------+-------+
| id   | name  |
+------+-------+
|    2 | Jacky |
+------+-------+
1 row in set (0.00 sec)
~~~~

In these examples we are using the root user of the MySQL server to perform these operations. The root user has a lot of privileges, which might be destructive when used in an improper way. As such, it is desirable to create users with less privileges. 

~~~~
mysql> CREATE USER 'username'@'%' IDENTIFIED BY 'password';
Query OK, 0 rows affected (0.00 sec)

mysql> GRANT ALL PRIVILEGES ON test.* TO 'username'@'%';
Query OK, 0 rows affected (0.00 sec)

mysql> quit
Bye
~~~~

Now we login with the newly created user:

~~~~
$ mysql -u username -p
Enter password: 
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 7
Server version: 5.7.17-0ubuntu0.16.04.1 (Ubuntu)

Copyright (c) 2000, 2016, Oracle and/or its affiliates. All rights reserved.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> 
~~~~

As you can see, this newly created users sees less databases than the root user:

~~~~
mysql> SHOW DATABASES;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| test               |
+--------------------+
2 rows in set (0.00 sec)
~~~~

Because we grant ALL privileges on the test database to this user, this user is able to USE the test database, including INSERT, UPDATE, and DELETE.

~~~~
mysql> USE test;
Reading table information for completion of table and column names
You can turn off this feature to get a quicker startup with -A

Database changed
mysql> SHOW TABLES;
+----------------+
| Tables_in_test |
+----------------+
| users          |
+----------------+
1 row in set (0.00 sec)

mysql> SELECT * FROM users;
+------+-------+
| id   | name  |
+------+-------+
|    2 | Jacky |
+------+-------+
1 row in set (0.00 sec)
~~~~

If you are not familiar with MySQL, we recommend that you go through the following tutorial. There are many other good tutorials on the web and you might want to use other tutorials that you find helpful. 

* [MySQL by Examples for Beginners](https://www.ntu.edu.sg/home/ehchua/programming/sql/MySQL_Beginner.html)

**(2) Connect to a Remote MySQL Server**

Launch another EC2 instance with Ubuntu 16.04. SSH into the EC2 instance and install the standard MySQL client:

~~~~
$ sudo apt-get update
$ sudo apt-get install mysql-client
~~~~

It is quite likely that you are not able to connect to your MySQL server. In the following example, the IP address belongs to the EC2 instance running your MySQL server:

~~~~
$ mysql -h 172.31.10.225 -u username -p
Enter password: 
ERROR 2003 (HY000): Can't connect to MySQL server on '172.31.10.225' (111)
~~~~

When you are not able to connect to a remote server running on an EC2 instance, the first thing to check is whether the security group on the source EC2 instance (the MySQL client) allows the outbound traffic to the destination EC2 instance (the MySQL server), and whether the security group on the destination EC2 instance (the MySQL server) allows the inbound traffic from the source EC2 instance (the MySQL client). It should be noted that the MySQL server runs on port 3306. When the MySQL client initiates a connection to the MySQL server, the MySQL client uses an ephemeral port and the port number is not known to you before the connection is created. Here we assume that you know enough about security group and you have the proper security group in place.

More importantly, we need to make sure that the MySQL server is accepting connections from the outside. From the EC2 instance running the MySQL server, we run the following command to do a quit test. As we can see, the connection is successful when we attempt to connect to port 3306 on localhost, but is refused when we attempt to connect to port 3306 using the private IP address. This indicates that the MySQL server is listening (and accepting connections from) localhost only.

~~~~
$ telnet localhost 3306
Trying 127.0.0.1...
Connected to localhost.
Escape character is '^]'.
[
5.7.17-0ubuntu0.16.04.W
        {)G           ?0h-,5pd
             mysql_native_password^]
telnet> quit
Connection closed.

ubuntu@ip-172-31-10-225:~$ telnet 172.31.10.225 3306
Trying 172.31.10.225...
telnet: Unable to connect to remote host: Connection refused
~~~~

On Ubuntu 16.04, the MySQL server configuration is stored in /etc/mysql/mysql.conf.d/mysqld.cnf. Use a text editor to open this file, and find the following lines:

~~~~
#
# Instead of skip-networking the default is now to listen only on
# localhost which is more compatible and is not less secure.
bind-address            = 127.0.0.1
~~~~

As we can see, MySQL is configure to listen to 127.0.0.1 (localhost) only. We will change it to the private IP address of the EC2 instance for the time being.

~~~~
#
# Instead of skip-networking the default is now to listen only on
# localhost which is more compatible and is not less secure.
bind-address            = 172.31.10.225
~~~~

Save the configuration file and restart the MySQL server:

~~~~
$ sudo service mysql restart
~~~~

Now we do another telnet test from the MySQL server. As you can see, now you can telnet to port 3306 on the MySQL using its private IP address. If you do the same test from the MySQL client, you should be able to see the same result. If you do not see the same result, double check your security group rules.

~~~~
$ telnet 172.31.10.225 3306
Trying 172.31.10.225...
Connected to 172.31.10.225.
Escape character is '^]'.
[
5.7.17-0ubuntu0.16.04.1MJ#lN2Gh/jc:}#Kmmysql_native_password^]
telnet> quit
Connection closed.
~~~~

Now we connect to the MySQL server from your MySQL client:

~~~~
$ mysql -h 172.31.10.225 -u username -p
Enter password: 
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 4
Server version: 5.7.17-0ubuntu0.16.04.1 (Ubuntu)

Copyright (c) 2000, 2016, Oracle and/or its affiliates. All rights reserved.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> USE test;
Reading table information for completion of table and column names
You can turn off this feature to get a quicker startup with -A

Database changed
mysql> SHOW TABLES;
+----------------+
| Tables_in_test |
+----------------+
| users          |
+----------------+
1 row in set (0.00 sec)
~~~~

**(3) Launch an RDS MySQL Instance**

As you can see from the many options in your MySQL server configuration file, managing a MySQL server can be quite a complicate job. From now on, we do not want to manage our own MySQL servers. We will use the RDS MySQL service instead.

Terminate the EC2 instance running your MySQL server. Keep the EC2 instance running your MySQL client. Launch an RDS MySQL instance and connect to it from the MySQL client. You will probably need the following AWS documentation to get started. 

* [Creating a DB Instance Running MySQL](http://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_CreateInstance.html)

* [Connecting to a DB Instance Running MySQL](http://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ConnectToInstance.html)

Now you have an RDS MySQL instance and you are able to connect to it using the standard MySQL client. (If you are not able to connect to the RDS MySQL instance, check your security group rules.) Try to create a new database with a couple of tables, do some INSERT, UPDATE, DELETE. 

At this point, you should use the AWS CLI to do the following:

* [describe-db-instances](http://docs.aws.amazon.com/cli/latest/reference/rds/delete-db-instance.html)
* [create-db-snapshort](http://docs.aws.amazon.com/cli/latest/reference/rds/create-db-snapshot.html)
* [describe-db-snapshots](http://docs.aws.amazon.com/cli/latest/reference/rds/describe-db-snapshots.html)
* [restore-db-instance-from-db-snapshot](http://docs.aws.amazon.com/cli/latest/reference/rds/restore-db-instance-from-db-snapshot.html)