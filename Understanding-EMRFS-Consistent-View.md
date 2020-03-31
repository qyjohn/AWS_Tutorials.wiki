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
bucket="my-s3-bucket-name"
aws s3 cp test.txt s3://$bucket/
hdfs dfs -cat s3://$bucket/test.txt
~~~~

Looking into the DynamoDB table, you will see the content remains the same. That is: (a) using the AWS CLI to create files on S3 does not create entries in EMRFS metada; and (b) S3 objects read by EMRFS are not automatically added to the metadata. 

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
| /my-s3-bucket-name | test.txt | 0 | 1585696510965 | CAEQABgA | d577273ff885c3f84dadb8578bb41399 |