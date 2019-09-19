In this tutorial, we will cover some basic techniques in using the AmazonDynamoDBClient in the AWS SDK for Java to interact with the DynamoDB service. This tutorial requires you to create a DynamoDB table with a partition key (hash, S) and a range key (sort, N). The source code used in this tutorial is available in the code repo under the *DynamoDB* folder. 

### (1) Demo 101

In the following demo, we create an AmazonDynamoDBClient and use the client to PutItem to the DynamoDB table in a while(true) infinite loop. Assuming that (a) you are running this code on an EC2 instance that is reasonably big (such as c5.2xlarge or c5.4xlarge), and (b) the DynamoDB table has sufficient provisioned write capacity units (such as 10,000 WCU), how many items can you write to the table in a second?

~~~~
import java.util.*;
import com.amazonaws.regions.*;
import com.amazonaws.services.dynamodbv2.*;
import com.amazonaws.services.dynamodbv2.model.*;
import com.amazonaws.services.dynamodbv2.document.*;
import com.amazonaws.services.dynamodbv2.datamodeling.*;

public class DDB_101
{
        public AmazonDynamoDBClient client;
	public String tableName = "java-demo";

        public DDB_101()
        {
                client = new AmazonDynamoDBClient();
                client.configureRegion(Regions.AP_SOUTHEAST_2);
        }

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

        public static void main(String[] args)
        {
		try 
		{
			DDB_101 test = new DDB_101();
			test.run();
		} catch (Exception e) 
		{
			System.out.println(e.getMessage());
			e.printStackTrace();
		}
        }
}
~~~~

