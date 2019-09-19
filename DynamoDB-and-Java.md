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

The answer to this question depends on the average time needed to complete a PutItem API call. As we know, DynamoDB is expected to offer single digit millisecond latency. As such, it is reasonable to make the assume that the round-trip latency for the PutItem API call is between 5 to 10 ms. This gives 100 to 200 PutItem requests per second.

Run the above-mentioned program, and review the SuccessfulRequestlatency metric (sample count) for PutItem API calls, we notice that there a approximately 10,000 sample code in a minute, which is about 170 PutItem API calls per second.  

### (2) Demo 102

To take full advantage of the provisioned WCU on the above-mentioned DynamoDB table, we need to use multiple threads in the application. The following example demonstrates how to achieve this.

~~~~
import java.util.*;
import com.amazonaws.regions.*;
import com.amazonaws.services.dynamodbv2.*;
import com.amazonaws.services.dynamodbv2.model.*;
import com.amazonaws.services.dynamodbv2.document.*;
import com.amazonaws.services.dynamodbv2.datamodeling.*;

public class DDB_102 extends Thread
{
        public AmazonDynamoDBClient client;
	public String tableName = "java-demo";

        public DDB_102()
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
			int threads = Integer.parseInt(args[0]);
			DDB_102[] workers = new DDB_102[threads];
			for (int i=0; i<threads; i++)
			{
				workers[i] = new DDB_102();
				workers[i].start();
			}
		} catch (Exception e) 
		{
			System.out.println(e.getMessage());
			e.printStackTrace();
		}
        }
}
~~~~

Run this demo code with 4 threads, now you can see that we are not performing approximately 40,000 PutItem API calls in am minute, which is about 660 requests per second. As you can see, it is not difficult to improve the performance of a traditional single-thread application with a multi-thread implementation. 

Run the demo with more threads, for example, 8, 16, 32 threads. Observe the changes in performance (requests per second) when the number of threads changes.