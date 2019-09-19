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

In demo.csv, we have 100,000 lines representing 100,000 items to be loaded into the DynamoDB table. This test data is generated by the GenData class. Each line is similar to the sample data shown below. If we import the data with a single thread, this would require about 600 seconds (with 165 requests per second). 

~~~~
e98fbf55-3f23-4e60-b8f6-2fc22191a739,435719,e98fbf55-3f23-4e60-b8f6-2fc22191a739-435719
2d19aec7-b645-443a-b946-89ca3b7aa9ad,739039,2d19aec7-b645-443a-b946-89ca3b7aa9ad-739039
cca9f3d9-b416-47a9-9a5b-154a4012d2f8,288423,cca9f3d9-b416-47a9-9a5b-154a4012d2f8-288423
d336f39f-b191-4eb7-8222-7504440ec21a,652087,d336f39f-b191-4eb7-8222-7504440ec21a-652087
5dcb27a5-00a3-48f0-b467-6a9fac532b08,974111,5dcb27a5-00a3-48f0-b467-6a9fac532b08-974111
5949aaa6-4643-4328-b103-323904c0aa18,702956,5949aaa6-4643-4328-b103-323904c0aa18-702956
~~~~

The following code demonstrates how to load the input data into a [ConcurrentLinkedQueue](https://docs.oracle.com/javase/7/docs/api/java/util/concurrent/ConcurrentLinkedQueue.html). If you run this demo with 10 threads, you can effectively reduce the execution time to about 60 seconds. 

~~~~
import java.io.*;
import java.util.*;
import java.util.concurrent.atomic.AtomicInteger;
import java.util.concurrent.ConcurrentLinkedQueue;
import com.amazonaws.regions.*;
import com.amazonaws.services.dynamodbv2.*;
import com.amazonaws.services.dynamodbv2.model.*;
import com.amazonaws.services.dynamodbv2.document.*;
import com.amazonaws.services.dynamodbv2.datamodeling.*;

public class DDB_104 extends Thread
{
	public AmazonDynamoDBClient client;
	public String tableName = "java-demo";
	public AtomicInteger counter;
	public ConcurrentLinkedQueue<String> queue;

	public DDB_104(AtomicInteger counter, ConcurrentLinkedQueue<String> queue)
	{
		this.counter = counter;
		this.queue = queue;
		client = new AmazonDynamoDBClient();
		client.configureRegion(Regions.AP_SOUTHEAST_2);
	}

	public void run()
	{
		String line = queue.poll();
		while (line != null)
		{
			try 
			{
				String data[] = line.split(",");
				HashMap<String, AttributeValue> item = new HashMap<String, AttributeValue>();
				item.put("hash", new AttributeValue(data[0]));
				item.put("sort", new AttributeValue().withN(data[1]));
				item.put("val", new AttributeValue(data[2]));
				PutItemRequest putItemRequest = new PutItemRequest().withTableName(tableName).withItem(item);
	                        client.putItem(putItemRequest);
				counter.incrementAndGet();
				line = queue.poll();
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
			String file = args[1];
			ConcurrentLinkedQueue<String> queue = new ConcurrentLinkedQueue<String>();
			BufferedReader reader = new BufferedReader(new FileReader(file));
			String line = reader.readLine();
			while (line != null) {
				queue.add(line);
				line = reader.readLine();
			}

                        AtomicInteger counter = new AtomicInteger();
                        PrintCounter pc = new PrintCounter(counter);
                        pc.start();
			DDB_104[] workers = new DDB_104[threads];
			for (int i=0; i<threads; i++)
			{
				workers[i] = new DDB_104(counter, queue);
				workers[i].start();
			}
			for (int j=0; j<threads; j++)
			{
				workers[j].join();
			}
			System.exit(0);
		} catch (Exception e) 
		{
			System.out.println(e.getMessage());
			e.printStackTrace();
		}
	}
}
~~~~

### (5) Understanding Connection Pool

The AmazonDynamoDBClient maintains a connection pool. You can observe the number of connections with the following command. Please note that not all connections to port 443 are created by your application.

~~~~
watch "netstat -np | grep 443"
~~~~

The following demo code launch multiple threads to perform PutItem to the DynamoDB table. In each thread, sleep for a certain interval (with a certain level of randomness) between each PutItem API call. It should be noted that only one AmazonDynamoDBClient is created on the application level, which is shared by all threads.

~~~~
import java.util.*;
import com.amazonaws.regions.*;
import com.amazonaws.services.dynamodbv2.*;
import com.amazonaws.services.dynamodbv2.model.*;
import com.amazonaws.services.dynamodbv2.document.*;
import com.amazonaws.services.dynamodbv2.datamodeling.*;

public class DDB_105 extends Thread
{
	public AmazonDynamoDBClient client;
	public String tableName = "java-demo";
	public int delay;

	public DDB_105(AmazonDynamoDBClient client, int delay)
	{
		this.client = client;
		this.delay  = delay;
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
				sleep(r.nextInt(delay));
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
			int delay   = Integer.parseInt(args[1]); // delay in milliseconds
			AmazonDynamoDBClient client = new AmazonDynamoDBClient();
			client.configureRegion(Regions.AP_SOUTHEAST_2);

			DDB_105[] workers = new DDB_105[threads];
			for (int i=0; i<threads; i++)
			{
				workers[i] = new DDB_105(client, delay);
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

Run this demo code with 2 or 3 threads, with a 10000 ms interval. You will see that at the beginning you have 2 or 3 connections established. However, after a while (such as 2 minutes), only one connection is preserved. 

Run the same demo with 2 or 3 threads, with a 10 ms interval. You will see that all connections are preserved in the long term. 

Persistent connection being dropped on the client side. 

Persistent connection being dropped on the server side.

### (6) Timeout and Retry


### (7) The Consequence Of The Automatic Retry Mechanism

### (8) Throttling and Burst Capacity

### (9) Internal Server Error



