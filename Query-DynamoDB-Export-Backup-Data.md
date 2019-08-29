You would like to know whether it is possible to query the DynamoDB backup data produced by Data Pipeline. You have tested org.apache.hadoop.hive.dynamodb.DynamoDBExportSerDe but it did not seem to be working. 

At AWS Support we are not aware of any documented way to directly query the DynamoDB backup data produced by Data Pipeline (apart from the year.n method which you are already aware of). The above-mentioned DynamoDBExportSerDe class was created for backup / restore purposes only. At AWS we think about this, and we think that you might be able to achieve what you want with a table with the JSON SerDe and a view. For example:

CREATE EXTERNAL TABLE ddb_export_table(
  year struct<n:bigint>, 
  last_updated_at struct<n:bigint>, 
  body_class struct<s:string>, 
  created_at struct<n:bigint>, 
  make_model_code struct<s:string>, 
  countries struct<ss:array<string>>, 
  fuel_type struct<s:string>, 
  attributes_confirmed struct<s:string>)
ROW FORMAT SERDE  'org.openx.data.jsonserde.JsonSerDe' 
LOCATION 's3://lyftqubole-development-iad/presto-tests/serde/dynamodb-export/';

CREATE VIEW ddb_view AS SELECT
  year.n AS year,
  last_updated_at.n AS last_updated,
  body_class.s AS body_class,
  created_at.n AS created_at,
  make_model_code.s AS make_model_code,
  countries.ss AS countries,
  fuel_type.s AS fuel_type,
  attributes_confirmed.s AS attributes_confirmed
FROM ddb_export_table;

SELECT * FROM ddb_view WHERE year=2013;

SELECT COUNT(*) FROM ddb_view WHERE year=2013;

I have tested this with the sample data you provided, and the above-mentioned technique was working for me. Please give this a try to see if it meets your project requirements. 

{"year":{"n":"2013"},"last_updated_at":{"n":"1564607918006"},"body_class":{"s":"sedan"},"created_at":{"n":"1564607918006"},"
make_model_code":{"s":"XXX"},"countries":{"sS":["CA","US"]},"fuel_type":{"s":"gas"},"attributes_confirmed":{"s":"could_not_c
onfirm"}}
