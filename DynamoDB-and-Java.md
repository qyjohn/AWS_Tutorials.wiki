In this tutorial, we will cover some basic techniques in using the AmazonDynamoDBClient in the AWS SDK for Java to interact with the DynamoDB service. This tutorial requires you to create a DynamoDB table with a partition key (hash, S) and a range key (sort, N). The source code used in this tutorial is available in the code repo under the *DynamoDB* folder. 

### Demo_101

DDB_101.java

~~~~
        public void run()
        {
                Random r = new Random();
                while (true)
                {
                        try 
                        {
                                String hash = UUID.randomUUID().toString();
                                int sort = r.nextInt(1000000);
                                String value = hash + "-" + sort;

                                HashMap<String, AttributeValue> item = new HashMap<String, AttributeValue>();
                                item.put("hash", new AttributeValue(hash));
                                item.put("sort", new AttributeValue().withN(Integer.toString(sort)));
                                item.put("val", new AttributeValue(value));
                                PutItemRequest putItemRequest = new PutItemRequest().withTableName(tableName).withItem(item);
                                client.putItem(putItemRequest);
                        } catch (Exception e) 
                        {
                                System.out.println(e.getMessage());
                                e.printStackTrace();
                        }
                }
        }
~~~~