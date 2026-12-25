---
author: Antoine Rey
categories:
  - experience-report
date: "2014-03-24T18:26:20+00:00"
toc: true
thumbnail: /logo/logo-jboss.svg
usePageBundles: true
summary: |-
  This post should only interest Java developers or JBoss administrators in charge of configuring **JBoss Messaging**,
  the JMS broker built into versions 4.3 and 5.x of the JBoss EAP application server.
  As a common thread, let's take the example of a Java EE application deployed in a JBoss pseudo-cluster where,
  as a technical architecture choice, **each JBoss server is autonomous**.
  As such, HTTP sessions are not shared between the different JBoss servers; the load balancer works with session affinity.
  In addition, each server has its own JMS queues (JBoss Messaging clustering is not used).
  The **JMS messages** are **persisted in a database**, Oracle in our case. Messages can be persisted in 2 ways:

  1. Use a different Oracle schema for each JBoss server in the cluster
  2. **Use the same schema for all the JBoss servers in the cluster**

  As JBoss Messaging supports **multi-tenancy**, this article explains how to implement the 2nd solution.


  ![JBoss Messaging architecture](/2014/03/plusieurs-jboss-messaging-meme-base/2014-04-jboss-messaging-meme-schema.png)
tags:
  - bug
  - jboss
  - jms
  - oracle
title: Several JBoss Messaging instances on the same database
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2014/03/several-jboss-messaging-instances-on-the-same-database/

---
![JBoss logo:right](/logo/logo-jboss.svg)This post should only interest Java developers or JBoss administrators in charge of configuring
**JBoss Messaging**, the JMS broker built into versions 4.3 and 5.x of the JBoss EAP application server.
As a common thread, let's take the example of a Java EE application deployed in a JBoss pseudo-cluster where,
as a technical architecture choice, **each JBoss server is autonomous**.
As such, HTTP sessions are not shared between the different JBoss servers; the load balancer works with session affinity.
In addition, each server has its own JMS queues (JBoss Messaging clustering is not used).
The **JMS messages** are **persisted in a database**, Oracle in our case. Messages can be persisted in 2 ways:

1. Use a different Oracle schema for each JBoss server in the cluster
1. **Use the same schema for all the JBoss servers in the cluster**

As JBoss Messaging supports **multi-tenancy**, this article explains how to implement the 2nd solution.

[![JBoss Messaging architecture](2014-04-jboss-messaging-meme-schema.png)](2014-04-jboss-messaging-meme-schema.png)

## Solution

The [JBoss Messaging administration manual](https://access.redhat.com/site/documentation/en-US/JBoss_Enterprise_Application_Platform_Common_Criteria_Certification/5/html/JBoss_Messaging_User_Guide/)
clearly explains how to configure JBoss Messaging in a cluster; the JMS queues are then shared by all the JBoss servers in the same cluster.
On the other hand, it remains vague about using the same database for several servers that are not clustered.

[![2014-04-jboss-messaging-meme-schema-tables-jbm](2014-04-jboss-messaging-meme-schema-tables-jbm.jpg)](2014-04-jboss-messaging-meme-schema-tables-jbm.jpg)
Technically, the JMS queues and their messages are saved in a set of 11 tables, prefixed with the three letters `JBM_`.
Our goal is for the data source dedicated to JBoss Messaging to be the same for all the servers.
These tables are thus shared by all the JBoss servers.

Without any specific settings, sending several JMS messages simultaneously from different servers generates the following warnings:

```default
2014-03-20 13:02:41,464 WARN [org.jboss.messaging.core.impl.JDBCSupport] (ajp-172.40.24.152-8009-20) SQLException caught,
java.sql.SQLIntegrityConstraintViolationException: ORA-00001: violation de contrainte unique (MYAPPUSER.SYS_C0018809)
at oracle.jdbc.driver.T4CTTIoer.processError(T4CTTIoer.java:439)
...
at org.jboss.messaging.core.impl.JDBCPersistenceManager.cacheID(JDBCPersistenceManager.java:1967)
```

The uniqueness constraint concerns the `JBM_ID_CACHE` table: the servers reserve the same message identifier.
To solve this problem, **each server must have its own
[`ServerPeerID`](https://access.redhat.com/site/documentation/en-US/JBoss_Enterprise_Application_Platform_Common_Criteria_Certification/5/html/JBoss_Messaging_User_Guide/c_configuration.html#sect-Unique_Server_Peer_ID)
identifier**.
This identifier is used in the `NODE_ID` column of the various JBoss Messaging tables.

The `JBM_POSTOFFICE` table will thus be populated with as many queues of the same name as there are ServerPeerIDs (2 here):

| POSTOFFICE_NAME | NODE_ID | QUEUE_NAME | COND | SELECTOR | CHANNEL_ID | CLUSTERED | ALL_NODES |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **JMS post office** | 1 | MyAppQueue | queue.MyAppQueue | | 3 | N | N |
| **JMS post office** | 2 | MyAppQueue | queue.MyAppQueue | | 7383 | N | N |

## Implementation

When starting JBoss, we pass the server identifier as a parameter (only an integer is accepted):

`-Djboss.messaging.ServerPeerID=<server identifier>`

Each server must have a distinct number, or you will run into the exception mentioned above again.

An alternative to using the `jboss.messaging.ServerPeerID` system property is to configure the `messaging-service.xml` file of each node
with the appropriate node number.

## Conclusion

To conclude, here are the advantages of the architecture presented in this post:

- Reduced database administration costs: no schema or instance to create for each node in the cluster.
- Same configuration for all the servers:
  - Makes it easier to deploy a new node
  - Reduces the risk of misconfiguration

Finally, provided that your database is properly sized, JBoss Messaging's multi-tenancy lets you go further
by using the same database to persist the JMS queues of servers running different applications.
