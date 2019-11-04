In this example, I used ipa.qyjohn.net:636 as my LDAPS server. The LDAPS server is built on RHEL 8.0 with FreeIPA. The following is the RedHat documentation on how to install FreeIPA.

https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/8/html-single/installing_identity_management/index

After setting up FreeIPA as my LDAPS server, I used the following steps to configure HiveServer2 to authenticate with LDAPS:

(1) Extra the self-signed certificates from the LDAPS server.

~~~~
$ openssl s_client -showcerts -verify 5 -connect ipa.qyjohn.net:636 < /dev/null | awk '/BEGIN/,/END/{ if(/BEGIN/){a++}; out="cert"a".pem"; print >out}' 
verify depth is 5
depth=1 O = QYJOHN.NET, CN = Certificate Authority
verify error:num=19:self signed certificate in certificate chain
verify return:1
depth=1 O = QYJOHN.NET, CN = Certificate Authority
verify return:1
depth=0 O = QYJOHN.NET, CN = ipa.qyjohn.net
verify return:1
DONE
~~~~

At this point I have extracted two certificate files from the LDAPS server, cert1.pem and cert2.pem.

(2) On EMR, the default key store is /etc/pki/ca-trust/extracted/java/cacerts, the password is "changeit". Before we mess up with the key store, we create a backup of it so that we can always go back to the original version.

~~~~
$ cd ~
$ cp /etc/pki/ca-trust/extracted/java/cacerts  cacerts.backup
~~~~

(3) Then we create a copy of the key store file to work on.

~~~~
$ cd ~
$ cp /etc/pki/ca-trust/extracted/java/cacerts  .
~~~~

(4) Import the LDAPS certificates into the key store. When the command asks for a password, answer "changeit".

~~~~
$ sudo keytool -import -trustcacerts -file cert1.pem -keystore cacerts -alias ipa-1
$ sudo keytool -import -trustcacerts -file cert2.pem -keystore cacerts -alias ipa-2
~~~~

(5) Replace the original key store with our modified version.

~~~~
$ sudo cp cacerts /etc/pki/ca-trust/extracted/java/cacerts
~~~~

(6) In /etc/hive/conf/hive-site.xml, I have the following configuration. You will need to modify them using your own parameters:

~~~~
<property>
  <name>hive.server2.authentication</name>
    <value>LDAP</value>
</property>
<property>
 <name>hive.server2.authentication.ldap.url</name>
   <value>ldaps://ipa.qyjohn.net:636</value>
</property>
<property>
<name>hive.server2.authentication.ldap.baseDN</name>
   <value>cn=users,cn=accounts,dc=qyjohn,dc=net</value>
</property>
~~~~

(7) Restart HiveServer2.

~~~~
$ sudo stop hive-server2
$ sudo start hive-server2
~~~~

(6) Test with beeline.

~~~~
$ beeline
Beeline version 2.3.5-amzn-1 by Apache Hive
beeline> !connect jdbc:hive2://ip-172-32-7-245:10000/
Connecting to jdbc:hive2://ip-172-32-7-245:10000/
Enter username for jdbc:hive2://ip-172-32-7-245:10000/: username
Enter password for jdbc:hive2://ip-172-32-7-245:10000/: *********
Connected to: Apache Hive (version 2.3.5-amzn-1)
Driver: Hive JDBC (version 2.3.5-amzn-1)
Transaction isolation: TRANSACTION_REPEATABLE_READ
0: jdbc:hive2://ip-172-32-7-245:10000/> 
~~~~
