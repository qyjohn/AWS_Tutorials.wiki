### Data Source

Create a Kinesis data stream with multiple shards, use the following python code to write some data into the stream:

~~~~
import boto3
import uuid
import random
import time
import json

boto3.set_stream_logger(name='boto3')
client = boto3.client('kinesis')
stream = 'my-stream'
while True:
    msg_id = str(uuid.uuid1())
    msg_rd = random.randrange(100)
    message = {'messagr_id': msg_id, 'count': msg_rd}
    client.put_record(StreamName=stream, Data=json.dumps(message), PartitionKey=msg_id)
    time.sleep(1)
~~~~