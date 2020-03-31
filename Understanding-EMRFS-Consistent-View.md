1. Creating the metadata table

~~~~
emrfs create-metadata
~~~~

Looking into the DynamoDB table, you will see the following item in it.

| hashKey | rangeKey | deletionTTL | lastModified | payload  |
|---|---|---|---|---|
| MultiKeyStoreTag | TableRole | 0 | 1585695395067 | AA==  |
