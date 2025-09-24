

# Key concepts

#### Warning 

- Don't use the term message !
- I need to explain Round Robin
- Google Pub/Sub has a similar achitecture with a Data Plane and a controller plane

### 🛎 The Server(s)


#### :knot: A Kafka Server (aka node)

A kafka server is a single instance of the kafka apache distribution running on a dedicated server 

![alt text](image-3.png)


Each node has a specific id ! (accessed with the property `node.id`)

#### 🎭 Controllers

With KRaft (remplacement of Zookeeper), Controllers are part of a Quorum.

 ![alt text](image-1.png)

#### 🫱🏾‍🫲🏼 The Broker


![alt text](image-2.png)

By default, you will always query data from the partition leader since:
__It's the first one to receive data from producers__, you can be sure it has the most up to date data.

Thus, read replica are created for other concerns such as:
- Data Storage, split partition leader evenly to ensure good scalability
- Fault Tolerance, enable failover when a leader dies
- Data Safety, same, with failover you ensure data is awalys available
- Load Distribution, ensure the load is distributed across evenly 

Here are the special cases where Follower reads are enabled:
- Special properties like `client.rack` allow some localisation to fetch data from a nearby broker
- `replica.selector.class` where you allow your client to fetch data from followers for better performance


#### Bootstrap Server

In Kafka, a bootstrap server is the initial point of contact for a Kafka client (producer or consumer). It allows the client to connect to the Kafka cluster and retrieve metadata about the cluster, such as the list of brokers and their partitions. Once the client has this metadata, it can directly communicate with the appropriate brokers in the cluster for producing or consuming messages.

![alt text](image-5.png)


#### 🛒 The Client(s)

A client communicates with the nodes in the cluster to interact with it in several ways.
At it's core, we can resume a Kafka Setup as a distributed system consisting of __servers__ and __clients__ interacting together.
Clients can write, read, process event data in parallel, by interacting with the kafka cluster.



##### Admin Client

Admin client are special types of clients used to interact (read/write) with the cluster metadata.
- See node status
- Add new node
- Change Controller Quorum configuration
- Modify/Delete new partition
- Modify/Delete topics 

##### Consumer Client

Consumer client, grouped into **consumer groups** are clients pools, identified with the same `group_id`
by the cluster, which consume the same partition.

Consumer group as a whole only consume message once. _**Having more than one consumer in a consumer group
is used for loead balancing purposes**_.


![alt text](image-6.png)

###### Consumer

##### Producer Client

##### Others

- Streams
- Kafka Connect (Sink, see below)
- KSQL Client

#### 🚰 The Sink

#### 𝍑 CDC (Change Data Capture) Streaming


### :book: The Topic

A topic can be seen as a single schema, single address "stream" of data, divided into partition for load balancing concerns. 
For a consumer, a topic is just a set of ___date___ ordered records
...

### 🎼 The Partition

A partition is a section of a topic, defined automatically or manually to ensure
replication in the cluster (see broker part.).

_The partitioning in Kafka is purely for distributing the load and ensuring high availability_

### The Record

A record is the smallest unit of data shared across the cluster, it contains
- __Headers__: Containing metadata about the record, optional
```json
{
    "content-type": "application/avro",
    "created-at": "1619192934000",
    "trace-id": "12345",
    "topic": "Topic-Name",
    "event-type": "Created",
}
```
- __Key__: Used to attribute a record to a specific partition and for consumer to access it, can be meaningful or not.
- __Value__: The actual data (Key can also contain business-relevant data)
- __Timestamp__: The time at which the event in the record took place, can be provided by the producer or is provided by the kafka cluster.

Conceptually the information in a Kafka Record can be visualized as
```
# Headers
{
    "content-type": "application/avro",
    "created-at": "1619192934000",
    "trace-id": "12345",
    "topic": "Topic-Name",
    "event-type": "Created",
}

# Key (Usually in String or Long format)
"SDFSQDAZF120315123213"

# Timestamp
123456789013

# Value (Usually Avro is the prefered Schema, here is the schema definition)
{
    "type": "record",
    "name": "details",
    "fields": [
        {
            "name": "fullname",
            "type": [
                "null",
                "string"
            ]
        },
        {
            "name": "addressline1",
            "type": [
                "null",
                "string"
            ]
        }
        {
            "name": "hobbies",
            "type": [
                "null",
                {
                    "type": "array",
                    "items": {
                        "name": "hobbies",
                        "type": "string",
                    }
                }
            ]
        }
    ]
}



```

![alt text](image-4.png)

### The Protocol (TCP)
...


### Schema Registry

...

### :teacher: The Coordinator

Used to be Zookeeper, moving from Kafka 2.8 onwards, replaced by Kraft 

- Configuration
- Naming service, who's in the class
- Leader Election 
- Synchronisation
- Group Membership
- Fault Tolerance


##### Kraft mode

Congratulations ! Your nodes can now be controllers !
Check out the properties file in your kafka installation 

```
├── opt
│   ├── kafka
│       ├── kraft
│           ├── broker.properties # configuration for a broker role
|           ├── controller.properties # configuration for a controller role
|           ├── server.properties # Configuration for a combined role
```

Now when you launch a kafka server you can use the desired configuration file

```shell
/opt/kafka/bin/kafka-server-start.sh /opt/kafka/config/kraft/server.properties
```