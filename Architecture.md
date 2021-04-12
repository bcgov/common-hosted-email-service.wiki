# Architecture

This page outlines the general architecture and design principles of CHES and is mainly intended for a technical audience, and for people who want to have a better understanding of how the system works.

## Infrastructure

The Common Hosted Email Service is designed from the ground up to be a cloud-native containerized microservice. It is intended to be operated within a Kubernetes/OpenShift container ecosystem, where it can dynamically scale based on incoming load and demand. The following diagram provides a general overview of how the three main components relate to one another, and how network traffic generally flows between the components.

![CHES Architecture](images/ches_infra_architecture.png)  
**Figure 1 - The general infrastructure and network topology of CHES**

### High Availability

The CHES API, Redis and Database are all designed to be highly available within the OpenShift environment. Redis achieves high availability by leveraging [Redis Cluster](https://redis.io/topics/cluster-tutorial), while the Database achieves high availability by leveraging [Patroni](https://patroni.readthedocs.io/en/latest/). CHES is designed to be a scalable and atomic microservice. On the OCP4 platform, depending on the incoming email request volume and the queue, there can be between 4 to 16 running replicas of the CHES microservice. This allows the service to reliably handle a large variety of request volumes and scale resources accordingly.

### Network Connectivity

In general, all network traffic follows the standard OpenShift Route to Service pattern. When a client connects to the CHES API, they will be going through OpenShifts router and load balancer, which will then forward that connection to one of the CHES API pod replicas. Depending on the request, that pod will connect to Redis, the external SMTP server and the Database to fulfill the request. Figure 1 represents the general network traffic direction through the use of the outlined fat arrows, and the direction of those arrows represents which component is initializing the TCP/IP connection.

Since this service may potentially have a huge volume of messages that need to be handled, these network connections are all designed to be pooled. This allows the service to avoid the overhead of the TCP/IP 3-way handshake that has to be done on every new connection and instead be able to leverage already existing connections to pipeline traffic and improve general efficiency. We pool connections from CHES to Redis, Patroni, and the SMTP server within our architecture. The OpenShift 4 Route and load balancer follows the general default scheduling behavior as defined by Kubernetes.

## Database Structure

In order to reliably track the status of email messages as they flow through CHES, we store that information in the Postgres database. The following diagram illustrates the general database schema tha we use in the system.

![CHES Database ERD](images/ches_infra_erd.png)  
**Figure 2 - The current Entity Relational Diagram of the CHES DB**

The database schema is relatively straight forwards as most of it focuses on tracking and event logging. Each interaction with CHES will be assigned a unique `transactionId` or shorthand `txId` and written into the `trxn` table. Every transaction can have one or more uniquely associated `messageId` or shorthand `msgId`. Each message id represents a unique email message in the system, and the `message` table contains all the directly relevant information representing that message.

The `queue` table is an append-only table which focuses on only recording when a message has changed states within the system, and for what reason. The queue state flow will be discussed in further detail on the [message queue state machine section](#message-queue-state-machine). The `status` table is also an append-only table which focuses on only recording when a message has changed states within the system, and for what reason. However, unlike the queue table, the message table is much less technical and instead focuses on the more general statuses as explained in the [Message Statuses](Message-Status) page.

Both the `txId` and `msgId` are uniquely generated UUIDv4 identifiers created by the CHES API, whereas the `statusId` and `queueId` are serially generated numbers from the database. We use UUIDs for the transaction and message ids because we want to ensure that messages are evenly distributed within the UUIDv4 space and avoid leaking potential information that can come as a result of using a serially incrementing index number. Statuses and queue indices are never exposed in the API which is why we are able to use serial 32 bit incrementing integers instead.

One of the benefits of using a serial primary key instead of a UUID is that the database is able to create and maintain more efficient indecies, while taking up less disk space as well. However, this is only viable as long as there are only less than 2.1 billion records. Any more than that and the index would need to be converted to BIGINT. Since we require a degree of randomity and anonymity in the transaction and message ids, we are forced to use random UUIDs instead, which do take up more disk space and are less easy to index.

The `statistic` table was formerly used to log what kind of incoming API operation was taking place, and acted as a denormalized replica of the message, trxn and status tables. However, we have recently deprecated this table from operations due to the unnecessary amount of strain double-writing transactions to the database became for each message. Since all of the data found in the statistic table can be easily reconstructed from all the other tables, we have removed this redundancy from our codebase. A future pending migration will be formally deleting that table from our DB schema.

## Message Queue State Machine

All email messages that flow through the CHES service will go through the following internal queue states. While these states are not directly visible through the `/status` endpoint, they will in most cases match and map to the statuses presented from that endpoint, albeit in less resolution and detail. The colored statuses should be somewhat analogous to what can be found from querying the status endpoint. The following diagram represents the entire state machine flow of what can happen to a message in CHES:

![CHES Queue States](images/ches_infra_queue_states.png)  
**Figure 3 - The internal queue states and valid transitions a message can have**

- `accepted` - The message has been recognized by CHES and written to the database
- `enqueued` - The message has been added to the Redis Bull queue
- `processing` - The message queue has begun processing this message
- `delivered` - The message has received a valid response from the SMTP server
- `completed` - The message has been dispatched to the SMTP server successfully and cleaned up
- `cancelled` - The message has been cancelled by the client and cleaned up
- `errored` - The message encountered an issue while processing
- `failed` - The message failed to dispatch to the SMTP server for some reason
- `promoted` - The message has been promoted by the client and should begin processing momentarily

After you issue an `/email` or `/merge` request and get an HTTP 201 Accepted, the message will enter accepted state, and will eventually move through the other states automatically. The only exception is the promoted queue state, which only happens when a client calls the `/promote` endpoint in one of the other valid states that is promotable.

Unlike the message status states, the message queue states represents every notable transition that can occur within the Redis Bull queue implementation. We track each transition event to the database as a transaction for operational reasons - mainly to trace and debug the general flow of messages and to understand what happened when.
