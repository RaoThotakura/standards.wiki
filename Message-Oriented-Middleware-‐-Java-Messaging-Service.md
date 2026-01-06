<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01//EN" "http://www.w3.org/TR/html4/strict.dtd">
<html>
<head>

<meta http-equiv="Content-Style-Type" content="text/css">

<meta name="Generator" content="Cocoa HTML Writer">
<meta name="CocoaVersion" content="2575.7">

</head>
<body>
<p class="p1"><strong>I. Introduction</strong></p>
<p class="p1"><strong>WebLogic JMS overview</strong></p>
<p class="p1">Java Message Service (JMS) allows Java programs to exchange messages with other Java programs sharing a messaging system. A messaging system accepts messages from "producer" clients and delivers them to "consumer" clients.</p>
<p class="p1">Messaging systems, sometimes called Message-Oriented Middleware (MOM) products, enable Java clients to use their services by supplying a Java layer called a JMS Provider, which implements JMS for the specific product.</p>
<p class="p1">WebLogic JMS implements the JavaSoft JMS specification version 1.0.1. WebLogic JMS includes a full-featured messaging system, which can be configured by setting properties in the weblogic.properties file, from the WebLogic Console, or programmatically, using the JMS interfaces. Configuration properties are described in the Configuring WebLogic JMS section of this document.</p>
<p class="p1">You can use WebLogic JMS with the other WebLogic Server APis and facilities, such as Enterprise Java Beans (EJBeans), JDBC connection pools, Servlets, and RMI. JMS operations can participate in transactions with other Java APIs that use the Java Transaction API.</p>
<p class="p1">WebLogic JMS has some similarities to WebLogic Events, a proprietary publish/subscribe (pub/sub) messaging system implemented prior to the release of the JMS specification. Below is a summary of the main areas in which these systems differ. Refer to the appropriate Developer Guide for more information on these features.</p>

<strong>Feature</strong> | <strong>WebLogic JMS</strong> | <strong>WebLogic Events</strong>
-- | -- | --
messaging models | point-to-point and pub/sub | pub/sub only
guaranteed message delivery order | supported | not supported
message persistence | supported | not supported
message selectors | SQL-like selector | Evaluate class
relative system overhead | heavyweight | lightweight
topic hierarchy | not supported | supported


<p class="p1"><strong>JMS messaging models</strong></p>
<p class="p1">JMS supports two messaging models: point-to-point (PTP) and publish/subscribe. The terms "message producer" and</p>
<p class="p1">"message consumer" describe clients that send and receive messages in either of the models, although each model has its own specific terms for producers and consumers.</p>
<p class="p1"><strong>Point-to-point messaging</strong></p>
<p class="p1">The point-to-point messaging model is based on message Queues. A QueueSender (producer) sends a message to a specified Queue. A QueueReceiver (consumer) receives messages from the Queue. A Queue can have multiple QueueSenders and QueueReceivers, but an individual message can only be delivered to one QueueReceiver. If multiple QueueReceivers are listening for messages on a Queue, WebLogic JMS determines which will receive the next message. If no QueueReceivers are listening on the Queue, messages remain in the Queue until a QueueReceiver attaches to the Queue.</p>
<p class="p1"><strong>Publish/subscribe messaging</strong></p>
<p class="p1">The publish/subscribe messaging model is organized around Topics. TopicPublishers (producers) send messages to a Topic. TopicSubscribers (consumers) retrieve messages from a Topic. Unlike the point-to-point model, many TopicSubscribers can receive the same message.</p>
<p class="p1">The PTP and pub/sub messaging models are very similar. They are implemented with classes that extend common root classes. For example, the PTP: <i>javax.jms.Queue</i> class and the pub/sub <i>javax.jms.Topic</i> class each extend a common <i>javax.jms.Destination class</i>.</p>
<p class="p1">A newly created Connection is stopped -- no messages are received until the Connection is started. Typically, the other JMS objects are set up to handle messages before the Connection is started. Messages may be produced on a stopped Connection, but cannot be delivered to a stopped connection.</p>

The object hierarchy is below:

Connection
 - Session
   - MessageProducers
   - MessageConsumers

QueueConnection
 - QueueSession

TopicConnection
 - TopicSession

<code>
&lt;Connection&gt;
    &lt;Session&gt;
        &lt;MessageProducer/&gt;
        &lt;MessageConsumer/&gt;
    &lt;/Session&gt;
&lt;/Connection&gt;
</code>

<code>
&lt;QueueConnection&gt;
    &lt;QueueSession&gt;
        &lt;MessageProducer::QueueSender/&gt;
        &lt;MessageConsumer::QueueReceiver/&gt;
        &lt;QueueBrowser/&gt;
    &lt;/QueueSession&gt;
&lt;/QueueConnection&gt;
</code>

<code>
&lt;TopicConnection&gt;
    &lt;TopicSession&gt;
        &lt;MessageProducer::TopicPublisher/&gt;
        &lt;MessageConsumer::TopicSubscriber/&gt;
    &lt;/TopicSession&gt;
&lt;/TopicConnection&gt;
</code>

<p class="p1"><strong>Sessions</strong></p>
<p class="p1">A JMS Session is a context for producing and consuming messages. A Session creates MessageProducers and MessageConsumers, the objects that transmit and receive messages. A Session can also create a temporary Queue or Topic, which exists only for the duration of the session. Sessions are created by the JMS Connection.QueueConnections create QueueSessions and TopicConnections create TopicSessions.</p>
<p class="p1">Sessions can be transacted. A transacted Session has one active transaction at a time. Messages sent or received during a transaction are treated as an atomic unit. If the client rolls back the transaction, the messages it received during the transaction are not acknowledged and messages it sent are discarded. When a client commits a transaction, all of the messages received during the transaction are acknowledged by the messaging system and messages it sent are accepted for delivery. JMS can participate in distributed transactions with other Java services that use the Java Transaction Service (JTS), such as EJB. The javadocs for JTS are on the JavaSoft website.
<p class="p1">To guarantee that messages are delivered, Sessions retain received messages until the receiving client acknowledges them. When a Session is transacted, the acknowledgement is automatic -- a side effect of committing the transaction.
<p class="p1">In non-transacted Sessions, the client creating the Session selects one of three acknowledgement modes.</p> <p class="p1">The most efficient in terms of resource usage is <strong>DUPS_OK_ACKNOWLEDGE</strong>, which allows the session to "lazily" acknowledge receipt on behalf of the client.This mode can result in duplicate messages if there is a failure and you should avoid it if your application is not able to handle duplicates. </p><p class="p1">If you create a Session with <strong>AUTO_ACKNOWLEDGE</strong>, the Session acknowledges receipt of a message when the client method that receives the message has returned from processing it.</p><p class="p1"> A Session created with <strong>CLIENT_ACKNOWLEDGE</strong> relies on the client to call an acknowledge method on a received message. Once this method is called, the Session acknowledges all messages received since the last acknowledgement. This allows the client to receive and process a batch of messages and then acknowledge them all with one call.</p>
<code>
    public void init (Context ctx, String topicName) throws NamingException, JMSException {
        connectionFactory = (TopicConnectionFactory) ctx.lookup(JMS_FACTORY);
        connection = connectionFactory.createTopicConnection() ;
        connection.setClientID("trader");
        session = connection.createTopicSession(false, Session.AUTO_ACKNOWLEDGE);
        try {
            topic = (Topic) ctx.lookup(topicName);
        } catch (NamingException ne) {
            topic = session.createTopic(topicName);
            ctx.bind (topicName, topic);
        }
        subscriber = session.createDurableSubscriber(topic, "trader");
        connection.start();
    }
    private static InitialContext getInitialContext () throws NamingException {
        InitialContext ic = null;
        Hashtable env = new Hashtable();
        env.put(Context.INITIAL_CONTEXT_FACTORY, JNDI_FACTORY);
        env.put(Context.PROVIDER_URL, "http://venus.planet.raosystems.com: 7001");
        env.put(Context.SECURITY_PRINCIPAL, "system"); 
        env.put(Context.SECURITY_CREDENTIALS, "password");
        try {
            ic = new InitialContext(env);
        } catch (NamingException ne) {
            System.out.println("JNDI Exception: ");
            ne.printStackTrace();
        }
        return ic;
    }
</code>
<p class="p1"><strong>Destinations - Queues and Topics</strong></p>
<p class="p1">JMS Queues and Topics extend javax.jms.Destination. Queues manage messages for the point-to-point messaging model and Topics manage messages for the publish/subscribe model.</p>
<p class="p1">Client programs retrieve Queues and Topics with JNDI. Like ConnectionFactories, Queues and Topics can be configured in the weblogic.properties file, in the WebLogic Console, or programmatically by using JMS interfaces. As part of their configuration in the weblogic.properties file and in the WebLogic Console, Queues and Topics are automatically bound to JNDI names. If configured programmatically, the message destinations must be bound explicitly using the appropriate JNDI interface.</p>
<p class="p1">Clients can also create temporary Queues and Topics that exist only for the duration of the JMS connection in which they are created.</p>
<p class="p1">On the client side, Queue and Topic objects are handles to the object on the server. Their only methods simply return their names. To access them for messaging, you create message producers and consumers that attach to them.</p>

<p class="p1"><strong>MessageProducers and MessageConsumers</strong></p>
<p class="p1">The Session object creates message senders and receivers attached to Queues and Topics. The message sender/receiver objects are subclassed from the MessageProducer and MessageConsumer classes. A MessageProducer sends messages to a Queue or Topic. A MessageConsumer receives messages from a Queue or Topic. The point-to-point and pub/sub messaging models have different names for these objects, as this table shows:</p>

Base class | Point-to-point | Publish/subscribe
-- | -- | --
MessageProducer | QueueSender | TopicPublisher
MessageConsumer | QueueReceiver | TopicSubscriber


<p class="p1">The QueueReceiver and TopicSubscriber objects can be created with a message selector that specifies which messages are to be delivered to the client. The selector is a String patterned after the WHERE clause of an SQL SELECT Statement. The selector filters messages based on values of properties that are set in the message. Selectors are discussed in Using message selectors.</p>
<p class="p1">The client can request that messages be delivered synchronously or asynchronously. If synchronous, the client calls a receive method on the QueueReceiver or TopicSubscriber and blocks until a message arrives. If asynchronous, the client provides an implementation of the JMS MessageListener interface. When a message arrives, the onMessage() method of that implementation is called to receive the message.</p>
<p class="p1">With the point-to-point model, clients have the option of browsing queues by creating a QueueBrowser object in their QueueSession. This object produces an enumeration of the messages in the queue at the time the QueueBrowser is created -- a snapshot. The client can view the messages in the queue, but the messages are not considered "read" or removed from the queue.</p>
<p class="p1">There can be multiple Sessions with QueueReceivers for the same Queue. However, a message can only be delivered to one QueueReceiver. JMS does not specify which QueueReceiver will receive a message when there are multiple candidates.</p>
<p class="p1">With the publish/subscribe model, messages are delivered to multiple TopicSubscribers. TopicSubscribers can be non-durable or durable. With non-durable TopicSubscribers, messages are only delivered to clients with an active Session.
Messages sent to a Topic while a client is not listening are never seen by that client. With a durable subscription, WebLogic JMS stores messages in a database until the message has been delivered to all durable subscribers or has expired. The subscriptions, too, are stored in the database. The client can modify a durable subscription by creating a new one with the same client ID. To delete a durable subscription, the TopicSession has an unsubscribe method.</p>
<p class="p1">Another particular feature of the publish/subscribe model is that a client can have a JMS connection in which it both publishes to and subscribes to the same Topic. Since Topic messages are delivered to all subscribers, the client can receive messages it has published itself. A JMS client can set a NoLocal attribute on the TopicSubscriber to prevent WebLogic JMS from delivering messages sent from its own connection.</p>
<p class="p1"><strong>Messages</strong></p>
<p class="p1">A JMS message (javax.jms.Message) contains a set of standard header fields, application-specific properties, and a message body.</p>
<p class="p1"><strong>Message header fields</strong></p>
<p class="p1">JMS Messages contain a standard set of headers that are always transmitted with the message. They are available to message consumers that receive messages and some fields can be set by the message producers that send messages.</p>
<p class="p1"><i>JMSDestination</i></p>
<p class="p1">The JMSDestination field contains the destination (Queue or Topic name) where the message is to be delivered. The value of the field is set when the message is sent via the client's message producer. Any previous value is ignored.</p>
<p class="p1"><i>JMSDeliveryMode</i></p>
<p class="p1">The JMSDeliveryMode field contains either NON_PERSISTENT or PERSISTENT. NON PERSISTENT messages are not stored in the JMS database, so they can be lost following a failure. A PERSISTENT message is stored in the JMS database when the message is sent. The send operation is not considered successful until the message has been written to the database. A NON_PERSISTENT message is guaranteed to be delivered at most once. A PERSISTENT message is guaranteed to be delivered once, and only once.</p>
<p class="p1"><i>JMSTimestamp</i></p>
<p class="p1">The JMSTimestamp field contains the time the message was transferred from the client's MessageProducer to WebLogic JMS. The value stored in the field is a Java millis time value. The timestamp is written in the message when WebLogic JMS accepts the message for delivery, which may be later than when the client sends the message.</p>
<p class="p1"><i>JMSCorrelationID</i></p>
<p class="p1">The JMSCorrelationID field can be used to link messages. The field can hold a WebLogic JMS message ID, an application-specific string, or a byte array. A common use for this field is to set up requests and responses. When a client sends a message, it remembers its message ID. When a receiving client receives the message, it copies the message ID into the JMSCorrelationID field of a response message that it sends to the first client. All JMS message IDs start with an ID: prefix. If the JMSCorrelationID is used for some other application-specific string, it must not begin with the ID: prefix.</p>
<p class="p1">The byte[] JMSCorrelationID is available for external JMS providers and is not supported by WebLogic JMS. Calling setJMSCorrelationIDAsBytes) throws a java. lang. UnsupportedOperationException.</p>
<p class="p1"><i>JMSReplyTo</i></p>
<p class="p1">A client stores a Queue or Topic name in the JMSReplyTo field before sending a message. It is up to the receiving client to decide whether to reply to the message. The JMSReplyTo field can also be NULL, which may have a semantic meaning to the receiving client, such as a notification event.</p>
<p class="p1"><i>JMSRedelivered</i></p>
<p class="p1">The JMSRedelivered field is only of interest to a receiving client. If set, then JMS may have delivered the Message earlier. It can mean that the client has already received the message, but did not acknowledge it, or that the session's recover method was called to restart the session beginning after the last acknowledged message. See the section on Sessions for more information.</p>
<p class="p1"><i>JMSType</i></p>
<p class="p1">The JMSType field contains the message type identifier set by the sending client. The JMS specification allows some flexibility with this field in order to accommodate diverse JMS providers. Some messaging systems allow applications to formally define message types within the messaging system. For those systems, the JMSType field could contain a message type ID that provides access to the stored type definitions. WebLogic JMS does not restrict the use of this field.</p>
<p class="p1"><i>JMSExpiration</i></p>
<p class="p1">The client can set a time-to-live value on a message when it is sent. WebLogic JMS calculates the JMSExpiration value as the sum of the client's time-to-live and the current GMT. If the client specifies time-to-live as 0, JMSExpiration is set to 0, which means the message never expires.WebLogic JMS periodically scans the JMS database and deletes any persistent messages that have expired, including messages waiting to be delivered to durable subscribers.</p>
<p class="p1"><i>JMSPriority</i></p>
<p class="p1">JMS defines ten priority levels, 0 to 9. The lowest priority is 0. The sending client sets the priority level in the JMSPriority field before sending the message. Levels 0-4 are to be considered gradations of normal priority and level 5-9 are to be considered gradations of expedited priority. JMS does not require that JMS providers honor message priority, but only to "do their best." Currently, WebLogic JMS does not honor message priority. However, a simple priority mechanism can be implemented using message property fields.</p>
<p class="p1"><strong>Message property fields</strong></p>
<p class="p1">The property fields section of a Message contains additional header fields added by the sending client. The properties are standard Java name/value pairs. The values can be boolean, byte, short, int, long, float, double, and String data types.
Although message property fields may be used for application-specific purposes, JMS provides them primarily for use in message selectors. Message selectors allow clients to choose the messages they want to receive by providing a simple query string. The sending client can set message property fields to describe or classify a message in a standardized way so that interested receivers can choose it with their message selector. Since message selectors cannot reference the contents (body) of a message, some fields from the message contents may be duplicated as message property fields.</p>
<p class="p1"><strong>Message body</strong></p>
<p class="p1">The Message body contains the message content. JMS defines six message types:</p>

<p class="p1"><i>javax.jms.Message</i></p>
<p class="p1">Contains only message headers and properties, but no message body. All other message types extend Message.</p>
<p class="p1"><i>javax.jms.BytesMessage</i></p>
<p class="p1">Contains a stream of bytes, which must be understood by the sender and receiver. The access methods for this message type are stream-oriented readers and writers based on the java.io.DatalnputStream and java.io.DataOutputStream.</p>
<p class="p1"><i>javax.jms.StreamMessage</i></p>
<p class="p1">Similar to a BytesMessage, except that only Java primitive types are written to or read from the stream.</p>
<p class="p1"><i>javax.jms.ObjectMessage</i></p>
<p class="p1">Holds a single serializable Java object.</p>
<p class="p1"><i>javax.jms.MapMessage</i></p>
<p class="p1">Holds a set of name/value pairs where names are Strings and values are Java primitive types. The pairs can be read sequentially or randomly by specifying a name.</p>
<p class="p1"><i>javax.jms.TextMessage</i></p>
<p class="p1">Holds a single String. In addition to applications where it is natural to represent messages as text, the TextMessage can carry more complex data represented with XML.</p>
<code>
    public void receiveMessage() {
        try {
            System.out.printin ("Waiting to receive message....");
            Message msg = subscriber.receive(3600000);
            if ( msg instanceof TextMessage ) {
                msgText = ( (TextMessage) msg).getText();
            } else {
                msgText = msg.toString();
            }
        } catch ( JMSException jmse ) { 
            jmse.printStackTrace(); 
        }
        System.out.println("The received message: " + msgText);
    }

    private TextMessage msg;
    private String msgText;

</code>
<p class="p1"><strong>Configuring WebLogic JMS</strong></p>
<p class="p1">The WebLogic Server has built-in defaults for JMS, so you can use some JMS features without any special configuration. To use persistent messages or durable subscriptions, or to set up custom JMS applications the WebLogic administrator can perform any of these configuration tasks:</p>

<code>
    public final static String TOPIC="javax.jms.exampleTopic";
    private TopicConnection connection;
    private TopicSession session;
    private TopicSubscriber subscriber;
</code>

<p class="p1">1. Create a database for JMS.</p>
<p class="p1">2. Define a JDBC connection pool for the JMS database.</p>
<p class="p1">3. Define connection factories.</p>
<p class="p1">4. Define JMS Topics and Queues.</p>
<p class="p1">5. Create database tables for transacted. durable subscribers.</p>

<p class="p1">Once these steps are completed, JMS clients can begin sending and receiving messages through the JMS API.</p>
<p class="p1">You can use the WebLogic Console to perform most of this work. The Console lists JMS objects that have been created, allows you to create factories, Topics, and Queues. You can also initialize a database for JMS, which creates the JMS system tables.</p>
<p class="p1">The weblogic.properties file included in the WebLogic distribution has a section for WebLogic JMS properties, including properties you need to execute the JMS examples. Before you start the WebLogic Server, search the properties file for "WEBLOGIC JMS" and uncomment the properties for the examples you want to try. Also, you need a JDBC connection pool for some examples. Search for "DEMO CONNECTION POOL" to find the properties that define a connection pool on a Cloudscape database that is initialized for JMS.</p>
<p class="p1"><strong>Create a JMS database</strong></p>
JMS stores persistent messages in a database, accessed through a JDBC connection pool, which you define in the weblogic.properties file. If you do not use persistent messages, you do not need to assign a connection pool for JMS.
The JMS connection pool can use any database that you can access through a JDBC driver. WebLogic provides JDBC drivers for Oracle, Microsoft SQL Server, and Informix Dynamic Server. If the database can store Java objects directly (Cloudscape, for example) then JMS stores messages in the database as Java objects. Otherwise, Message objects are serialized and stored in a blob (or database vendor equivalent type) column.
<p class="p1">Important: If you combine JMS and EJBs in an application, and require operations on both within the same transaction, both must use the same database connection pool. See Using transactions with JMS for more information about developing JMS applications that use transactions.</p>
<p class="p1">The JMS examples are set up to work with the Cloudscape Java database. An evaluation version of Cloudscape is included in your WebLogic distribution and a "demo" database containing the JMS system tables is provided.
The JMS database contains five system tables, used internally by JMS. You can create the tables using the WebLogic Console or using the utils. Schema utility. The utils. Schema utility is a Java program that takes command line arguments to specify the JDBC driver, database connection information and the name of a file containing the semicolon-terminated SQL Data Definition Language (DDL) commands that create the database tables. By convention, the DDL file has a ddl extension. We have included DDL files for Cloudscape, MSSQL Server, IBM DB2, and Oracle databases.</p>
<p class="p1">To execute utils. Schema, your CLASSPATH must contain the weblogic/classes directory. Here is the syntax for the utils. Schema command:</p>

<p class="p1">java utils.Schema <i>url JDBC_driver [options] DDL file</i></p>
 <p class="p1"><i>url</i> The database connection URL. This is a colon-separated URL as defined by the JDBC specification.</p>
 <p class="p1"><i>JDBC_driver</i></p>
<p class="p1">The full package name of the JDBC Driver class.</p>
 <p class="p1"><i>options</i></p>
 <p class="p1">If the database requires a username and password, you supply them with options, like this:</p>
<p class="p1"><i>-u username -p password</i></p>
<p class="p1">You can also include the -verbose option, which causes utils. Schema to echo the SQL commands as they are executed.</p>
<p class="p1"><i>DDL file</i></p>
<p class="p1">The full pathname of a text file containing the SQL commands to execute. Lines beginning with pound signs #) are comments. An SQL command can span several lines and is terminated with a semicolon (;). The weblogic/classes/weblogic/jms/ddl directory contains JMS DDL files for Cloudscape, MSSQL Server, IBM DB2, and Oracle databases. You can copy and edit one of these files if you want to use a different database.</p>
<p class="p1">Here is a utils.Schema command to create the JMS tables in an Oracle server named DEMO, with the username "scott" and password "tiger":</p>
<p class="p1">java utils.Schema jdbc:weblogic: oracle:DEMO\</p>
 <p class="p1">weblogic.jdbc.oci.Driver-u scott -p tiger -verbose\</p>
<p class="p1">/weblogic/classes/weblogic/jms/ddl/jms_oracle.ddl</p>
<p class="p1">With the Cloudscape database, no username or password are required. However, the Cloudscape JDBC driver uses the cloudscape.system.home system property to find the directory containing its database files. You supply the value for this property with the -D Java command option. Also, you must have the Cloudscape classes in your CLASSPATH. If you are using the evaluation version of Cloudscape, add weblogic/eval/cloudscape/lib/embeddedJBMS.zip to your CLASSPATH before you execute utils. Schema. Here is the utils. Schema command for Cloudscape:</p>
<p class="p1">java -Dcloudscape.system.home=/wetlogic/eval/cloudscape/data \</p>
 <p class="p1">utils.Schema jdbc:cloudscape:demoPool; create-true \</p>
<p class="p1">COM.cloudscape.core.JDBCDriver -verbose \</p>
<p class="p1">/weblogic/classes/weblogic/jms/ddl/jms_cloudscape.ddl</p>
<p class="p1">The Cloudscape JDBC URL specifies the demo database, which is included in the WebLogic distribution. The JMS tables have already been created in this database. Running the utils. Schema command will drop the tables and recreate them. If you are using JMS and EJB together in transactions, you should create the JMS tables in the same database you use for EJB persistence. You define a single JDBC connection pool and then assign both EJB and JMS to that connection pool, as described in the next section.</p>
<p class="p1">The property, weblogic.jms.tableNamePrefix can be used to specify a prefix that is added to the table name when WebLogic JMS accesses the JMS tables. This is usefull when the DBMS requires a fully qualified name when accessing tables. For example, the following weblogic.properties entry:</p>
<p class="p1">weblogic.jms.tableNamePrefix=master.dbo.</p>
<p class="p1">would make WebLogic JMS reference master.dbo.JMSMessages rather than JMSMessages when accessing the JMSMessages table. Note that the trailing dot is necessary and the prefix should be of a form that will result in a valid table name when prepended to the JMS table name.
<p class="p1">The weblogic.jms.tableNamePrefix can also be used to differentiate the JMS tables of two different WebLogic Servers.
Therefore allowing the tables to be housed within a single DBMS. For example, server A's weblogic.properties file could contain the entry:</p>
<p class="p1">weblogic.jms.tableNamePrefix=A</p>
<p class="p1">and server B's weblogic.properties file could contain the entry: weblogic.jms.tableNamePrefix=B
In this scenerio, server A's JMS would reference A.JMSTableName (for example, AJMSMessage) and server B'S JMS would reference BJMSTableName (for example, BJMSMessage). Obviously, this scenerio would require the DDL files used to create the JMS tables to be modified to create table names that are consistent with the established prefixes.</p>
<p class="p1"><strong>Define a JMS connection pool</strong></p>
<p class="p1">Define a JDBC pool in the weblogic.properties file to provide access to the database. If you do not use persistent messages with JMS, you do not need to set up a connection pool for JMS. If you have already set up a pool for EJB persistence, you do not need to add another, but you must set the weblogic.jms.connectionPool shown below to the name of your EJB connection pool.</p>
<p class="p1">Here is an example JDBC connection pool definition using the Cloudscape JDBC driver:</p>
<p class="p1">weblogic.jdbc.connectionPool.demoPool=\</p>
<p class="p1">url-jdbc:cloudscape:demo;create-true;autoCommit-false,\</p>
<p class="p1">driver=COM.cloudscape.core.JDBCDriver,\</p>
<p class="p1">initialCapacity=1,\ </p>
<p class="p1">maxCapacity=5,\ </p>
<p class="p1">capacityIncrement=2</p>
<p class="p1">weblogic.allow.reserve.weblogic.jdbc.connectionPool.demoPool=everyone</p>
<p class="p1">weblogic.jms.connectionPool=demoPool</p>
<p class="p1">The name of the connection pool is "demoPool." The url parameter gives the JDBC driver's connection URL. "demo" is the name of the Cloudscape database you created for JMS. The driver parameter specifies the JDBC driver class, which must be in the CLASSPATH of the WebLogic Server. This connection pool is created when the WebLogic Server starts, with one active database connection. As more connections are required, connections are added to the pool 2 at a time until the maximum of 5 connections is reached.
<p class="p1">The weblogic.allow property permits all users to get connections from the connection pool. You can restrict this access control list (ACL) if you choose. The WebLogic "system" user and any user who sends JMS messages must be included in the list.</p>
<p class="p1"><strong>Define JMS Connection Factories, Queues, and Topics</strong></p>
<p class="p1">ConnectionFactories allow JMS clients to create JMS connections. They are configurable so that they create connections with predefined attributes. The JMS specification classifies ConnectionFactories, Queues, and Topics as
"administered" objects. They are configured by the messaging system administrator and added to the JNDI namespace to allow access to JMS clients.</p>
<p class="p1">To define a WebLogic JMS ConnectionFactory, add a weblogic.jms.connectionFactoryName property:</p>
<p class="p1">weblogic.jms.connectionFactoryName.factoryName=jndiName</p>

<code>
    public final static String JNDI_FACTORY="weblogic.jndi.WIInitialContextFactory";
    public final static String JMS_FACTORY="javax.jms.TopicConnectionFactory";
</code>

<p class="p1">The factory Name part of the property is a virtual name for this ConnectionFactory. The jndiName part is the string clients use to look up the ConnectionFactory in JNDI.</p>
<p class="p1">WebLogic JMS provides two default factories, javax.jms.QueueConnectionFactory and javax.jms.TopicConnectionFactory. Since you can use the default connection factories, you usually do not have to configure connection factories.</p>
<code>
    public final static String TOPIC="javax.jms.exampleTopic";
    private TextMessage msg;
    private TopicConnectionFactory connectionFactory;
    private TopicConnection connection;
    private TopicSession session;
    private TopicSubscriber subscriber;
    private Topic topic; 
    private String msgText;
</code>
<p class="p1">A ConnectionFactory can, however, be customized with three arguments: ClientID, DeliveryMode, and Transaction Timeout.</p>
<p class="p1"><i>ClientID</i></p>
<p class="p1">The ClientID argument sets the client ID for a durable subscription. Since only one JMS connection can use a durable subscription at a time, you would define a separate ConnectionFactory for each durable client.
Alternatively, you can use the default ConnectionFactory, which does not specify a ClientID. Then clients can create durable subscriptions by specifying unique client IDs to the createDurableSubscription method.</p>
<p class="p1"><i>DeliveryMode</i></p>
<p class="p1">The delivery mode can be persistent or nonpersistent. When you set the delivery mode to persistent, the messages sent from connections created by the ConnectionFactory are saved in the database by default. You can set the delivery mode on individual Messages, overriding the delivery mode specified for the Connection. a different delivery mode for messages. The delivery mode for Connections created by the the default connection factories is nonpersistent.</p>
<p class="p1"><i>TransactionTimeout</i></p>
<p class="p1">JMS transacted Sessions use a chained transaction mode -- a new transaction is begun whenever a transaction is committed or rolled back. Transaction Timeout specifies how many seconds WebLogic Server waits for a transaction to complete before it rolls back the transaction.</p>
<p class="p1">If you want to supply any of the ConnectionFactory arguments, add the following property:</p>
<p class="p1">weblogic.jms.connectionFactoryArgs.<i>factoryName</i>=\</p>
<p class="p1">ClientID=<i>clientID</i>,\ </p>
<p class="p1">DeliveryMode=<i>mode</i>,\</p>
<p class="p1">TransactionTimeout=<i>seconds</i></p>
<p class="p1">The factoryName has the same value as in the associated weblogic.jms.connectionFactoryName property.</p>
<p class="p1"><strong>Define JMS Queues and Topics</strong></p>
<p class="p1">The JMS Queues and Topics that clients access may be defined in the weblogic.properties file with weblogic.jms.queue and weblogic.jms.topic properties. (You can also define them with JMS APIs or in the WebLogic Console.) Here is the syntax for these properties:</p>
<p class="p1">weblogic.jms.queue.<i>queueName=jndiName</i></p>
<p class="p1">weblogic.jms.topic.<i>topicName=jndiName</i></p>
<code>
    public final static String TOPIC="javax.jms.exampleTopic";
    private Topic topic; 
</code>
<p class="p1">The <i>queueName</i> or <i>topicName</i> part is the name of the Queue or Topic property. The <i>jndiName</i> is the string that clients use to look up the Queue or Topic in the JNDI namespace.</p>
<p class="p1">The Queue and Topic used by several of the JMS examples are added to the JNDI namespace by default. The <i>jndiName</i> of the example Queue is <i>javax.jms.exampleQueue</i>. The <i>jndiName</i> of the example Topic is <i>javax.jms.exampleTopic.</i></p>
<p class="p1"><strong>Create database tables for transacted, durable subscribers</strong></p>
<p class="p1">This configuration task is relevant, only if your system uses persistent message delivery and may contain multiple, active, transacted, durable subscribers.</p>
<p class="p1">Internally, WebLogic JMS uses JMSMessageQueue tables to store the state of durable subscribers. By default, WebLogic JMS uses one table for all active durable subscribers. If the DBMS used as the backing store for JMS does not support row-level locking, this can lead to deadlocks in the system. MSSQL Server and Cloudscape do not support row-level locking. To avoid deadlocks, you can configure WebLogic JMS to use a separate JMSMessageQueue table for the transacted operations of each active durable subscriber by performing the following steps:</p>
<p class="p1">1.Create additional JMSMessageQueue tables in the database.</p>
<p class="p1">2.Define the maximum number of active, transacted, durable subscribers within the weblogic.properties file.</p>
<p class="p1"><strong>Create additional JMSMessageQueue tables</strong></p>
<p class="p1">The DDL files shipped in the weblogic/classes/jms/ddl directory can be modified to create additional JMSMessageQueue tables. Note that the number of tables created will serve as an upper limit to the number of active, transacted, durable subscribers allowed in your system. You should choose this number accordingly.</p>
<p class="p1">The following is the DDL syntax used to create the tables in a MSSQL Server database. If you are using another database, refer to the appropriate DDL file for the correct syntax.</p>
<p class="p1">CREATE TABLE JMSMessageQueue Tx<num> (consumerld int, messageld NUMERIC(12), state int);
where <num > is 0 to N-1 and N is the number of tables desired.</p>
<p class="p1">For example, if you want to create three tables, you must add the following lines to your DDL file:</p>
<p class="p1">CREATE TABLE JMSMessageQueue Tx0 (consumerld int, messageld NUMERIC(12), state int);</p>
<p class="p1">CREATE TABLE JMSMessageQueue Tx1 (consumerId int, messageld NUMERIC(12), state int);</p>
<p class="p1">CREATE TABLE JMSMessageQueue 1x2 (consumerld int, messageld NUMERIC(12), state int);</p>
<p class="p1"><strong>Define the maximum number of active, transacted, durable subscribers</strong></p>
<p class="p1">Within the weblogic.properties file, you must define the maximum number of active, transacted, durable subscribers with the weblogic.jms.max TransactedDurableSubscribers property. This value should be equal to the number of JMSMessageQueue tables created. For example, if you have created three tables, the following line must be added to the weblogic.properties file:
weblogic.jms.maxTransactedDurableSubscribers=3
<p class="p1">The default value for this property is zero, which indicates that all transactions will be done against a single JMSMessageQueue table. Again, this default behavior is fine for DBMSs that support row-level locking.</p>

</body>
</html>

