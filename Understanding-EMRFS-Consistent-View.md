### Creating the metadata table

~~~~
emrfs create-metadata
~~~~

Looking into the DynamoDB table, you will see the following item in it.

| hashKey | rangeKey | deletionTTL | lastModified | payload  |
|---|---|---|---|---|
| MultiKeyStoreTag | TableRole | 0 | 1585695395067 | AA==  |

### Copy a test file to S3 using the AWS CLI, then read the file using HDFS command.

~~~~
bucket="331982-syd"
aws s3 cp test.txt s3://$bucket/
hdfs dfs -cat s3://$bucket/test.txt
~~~~

Looking into the DynamoDB table, you will see the content remains the same. That is: (a) using the AWS CLI (which is outside of EMRFS) to create files on S3 does not create entries in EMRFS metada; and (b) S3 objects read with HDFS commands (using EMRFS) are not automatically added to the metadata. 

| hashKey | rangeKey | deletionTTL | lastModified | payload  |
|---|---|---|---|---|
| MultiKeyStoreTag | TableRole | 0 | 1585695395067 | AA==  |

#### EMRFS Sync

~~~~
emrfs sync s3://$bucket/
~~~~

Looking into the DynamoDB table, now you have the following items.

| hashKey | rangeKey | deletionTTL | lastModified | payload | eTag |
|---|---|---|---|---|---|
| MultiKeyStoreTag | TableRole | 0 | 1585695395067 | AA== |   |
| /331982-syd | test.txt | 0 | 1585696510965 | CAEQABgA | d577273ff885c3f84dadb8578bb41399 |

~~~~
$ aws s3 rm s3://$bucket/test.txt
delete: s3://331982-syd/test.txt

$ hdfs dfs -ls s3://$bucket/
20/03/31 23:23:35 ERROR consistency.ConsistencyCheckerS3FileSystem: No s3 object for metadata item /331982-syd/test.txt
20/03/31 23:23:35 INFO retry.RetryInvocationHandler: Exception while invoking ConsistencyCheckerS3FileSystem.listStatus over null. Retrying after sleeping for 16000ms.
com.amazon.ws.emr.hadoop.fs.consistency.exception.ConsistencyException: 1 items inconsistent (no s3 object for associated metadata item). First object: /331982-syd/test.txt
~~~~

As you can see, deleting the object from S3 using AWS CLI does not delete the metadata. This results in the EMRFS inconsistency issue shown in the above-mentioned example.

