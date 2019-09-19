In this tutorial, we will cover some basic techniques in using the AmazonDynamoDBClient in the AWS SDK for Java to interact with the DynamoDB service. This tutorial requires you to create a DynamoDB table with a partition key (hash, S) and a range key (sort, N). The source code used in this tutorial is available in the code repo under the *DynamoDB* folder. 

### (1) Simple PutItem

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

### (2) Multi-Thread Implementation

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

### (3) Global Counter

From time to time, you might want to observe the performance of your application from within your application. This requires a global counter that is shared among all threads. This can be achieved with the [AtomicInteger](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/atomic/AtomicInteger.html) class.

The following PrintCounter class prints out the counter every 10 seconds:

~~~~
import java.util.concurrent.atomic.AtomicInteger;

public class PrintCounter extends Thread
{
	public AtomicInteger counter;

        public PrintCounter(AtomicInteger counter)
        {
		this.counter = counter;
        }

	public void run()
	{
		while (true)
		{
			try
			{
				System.out.println(counter.get());
				sleep(10000);
			} catch (Exception e){}
		}
	}
}
~~~~

The following code demonstrates how to incorporate the counter into the previous threads:

~~~~
import java.util.*;
import java.util.concurrent.atomic.AtomicInteger;
import com.amazonaws.regions.*;
import com.amazonaws.services.dynamodbv2.*;
import com.amazonaws.services.dynamodbv2.model.*;
import com.amazonaws.services.dynamodbv2.document.*;
import com.amazonaws.services.dynamodbv2.datamodeling.*;

public class DDB_103 extends Thread
{
        public AmazonDynamoDBClient client;
	public String tableName = "java-demo";
	public AtomicInteger counter;

        public DDB_103(AtomicInteger counter)
        {
		this.counter = counter;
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
				counter.incrementAndGet();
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
			AtomicInteger counter = new AtomicInteger();
			PrintCounter pc = new PrintCounter(counter);
			pc.start();

			DDB_103[] workers = new DDB_103[threads];
			for (int i=0; i<threads; i++)
			{
				workers[i] = new DDB_103(counter);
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

### (4) Dealing With A Single Input Source

From time to time, you have a single input source (for example, the input data is stored in a single text file) but you still want to take advantage of multi-thread to achieve better performance. In this case, you will need to read the input data into a shared data structure, then share the input data across multiple threads.

In demo.csv, we have 100,000 lines representing 100,000 items to be loaded into the DynamoDB table. Each line is similar to the sample data shown below. If we import the data with a single thread, this would require about 600 seconds (with 165 requests per second). 

~~~~
91f9c0f4-daa3-11e9-b640-02372363c5d4,1820,91f9c0f4-daa3-11e9-b640-02372363c5d4+4788
91f9e1f6-daa3-11e9-8ba2-02372363c5d4,19,91f9e1f6-daa3-11e9-8ba2-02372363c5d4+19644
91fa0140-daa3-11e9-85ac-02372363c5d4,29825,91fa0140-daa3-11e9-85ac-02372363c5d4+3275
91fa2076-daa3-11e9-88e5-02372363c5d4,12163,91fa2076-daa3-11e9-88e5-02372363c5d4+30641
91fa3e80-daa3-11e9-aad1-02372363c5d4,15952,91fa3e80-daa3-11e9-aad1-02372363c5d4+23533
~~~~