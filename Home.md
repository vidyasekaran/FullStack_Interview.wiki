# JAVA Questions

1. Explain me about break and continue keyword?

for(int i=0;i<10;i++)
{
  
  if(i>5)
  
  continue;

S.o.println("Value of i"+i);

}

2. final keyword in variable,method and class.

3. Diff b/w hashcode and equals method - What if If two Objects are equal, according to the equals(Object) method, then hashCode() method must produce the same Integer on each of the two Objects.

4. Please explain what do you mean by an Abstract class and an Abstract method?

5. abstract class in Java is a class that can't be instantiated

Also, an abstract method name is followed by the abstract keyword.

Any concrete subclass that extends the abstract class must provide an implementation for abstract methods.

6. How is an Abstract class different from an Interface?

7. Method overloading and overriding with example

8. Final, finally and finalize same? 

9. How does the throw keyword differ from the throws keyword?

10. Could you explain various types of Exceptions in Java? Also, tell us about the different ways of handling them.

11. Checked Exceptions And unChecked Exceptions

12. Exceptions in Java are handled in two ways:

13. Declaring the throws keyword - public void add() throws Exception

14. Using try catch

15. Explain exception propagation?

16. How do you make a thread in Java? Give examples. Extends thread and implements runnable

17. String immutability explain

Scenario based question : 

**String str="     English is the most @popular      language $in the world      ";**

Task :  Remove blank spaces / special symbols and then print the vowels and its position in the string.


`8. What is String Pool in Java?

9. “Invalid Method Declaration; Return Type Required”

public class Circle
{
    private double radius;
    public CircleR(double r)
    {
        radius = r;
    }
    public diameter()
    {
       double d = radius * 2;
       return d;
    }
}

10. “Variable <X> Might Not Have Been Initialized”

int x;
if (condition) {
    x = 5;
}
System.out.println(x);

11. “Missing Return Statement”

public String[] OpenFile() throws IOException {

    Map<String, Double> map = new HashMap();

    FileReader fr = new FileReader("money.txt");
    BufferedReader br = new BufferedReader(fr);


    try{
        while (br.ready()){
            String str = br.readLine();
            String[] list = str.split(" ");
            System.out.println(list);               
        }
    }   catch (IOException e){
        System.err.println("Error - IOException!");
    }
}

# Advanced Java

1. Synchronise keyword usage

2. How do you create thread, how do you execute thread in java 8

2.1 Diff b/w arraylist and linked list 

2.2 diff b/w array and arraylist

2.3 failfast vs fail safe 

2.5 What do you understand about BlockingQueue in Java?

2.6 how do u synchronise arraylist - Collections.synchronizedList() method / CopyOnWriteArrayList.

3. Tell me some of the classes in collections framework

4. Following are the various constituents of the collections framework:

Classes – Array List, Linked List, Lists, and Vector

Interfaces – Collection, List, Map, Queue, Set, Sorted Map, and Sorted Set

Maps – HashMap, HashTable, LinkedHashMap, and TreeMap

Queues – Priority Queue

Sets – Hash Set, Linked Hash Set, and Tree Set

5. Please explain the various types of garbage collectors in Java?


Serial Garbage Collector–

Parallel Garbage Collector –

CMS Garbage Collector–

G1 Garbage Collector –

6. What do you understand by Synchronization in Java? What is its most significant disadvantage?

Answer: If several threads try to access a single block of code, then there is an increased chance of producing inaccurate results. Synchronization is used to prevent this.

Note: It is recommended to avoid implementing synchronization for all methods. This is because when only one thread can access the synchronized code, the next thread needs to wait. Consequently, it results in slower performance of the program.


# Java Memory Management and garbage collection

https://www.betsol.com/blog/java-memory-management-for-java-virtual-machine-jvm/

#  Java 8 features


1.Default methods in interfaces.

2.Optional class to avoid nullpointers.

3.Static methods in interfaces.

4.Functional programming

5.Lambda expressions.

6.Stream api (source - intermediate - terminal) - 

7. Difference between map and flatMap methods in Java 8

8. Async operation - CompletableFuture future.

9.Garbage collector in Java 8

a) Serial Garbage Collector

b) Parallel Garbage Collector

c) CMS Garbage collector: 

d) G1 Garbage Collector: Firstly G1 Garbage Collector is introduced in JDK 7. Initially, It was designed to provide better support for larger heap memory application. G1 Garbage Collector is the default garbage collection of Java 9.

Scenario based questions

You are pulling complete data from 2 tables Employee and Bank detail to process this which collection do u use and how do you process this data

You have Aadhar number and detail of complete detail of person. somebody enter Aadhar Then you need to display person detail which collection you use and how you process this?

# JavaScript - https://www.interviewbit.com/javascript-interview-questions/

1. How do you link css and javascript in a html file?

2. JS is it statically typed or dynamically typed? Explain?

3. You have a button in your html what you will do to add a listener to it in JS?

4. what is ES6?

ES6 stands for ECMAScript 6. ECMAScript was created to standardize JavaScript, and ES6 is the 
6th version of ECMAScript, it was published in 2015, and is also known as ECMAScript 2015.

# JQuery - https://www.interviewbit.com/jquery-interview-questions/

1. Is jQuery a JavaScript or JSON library file?

jQuery is said to be a library of single JavaScript file which consists of DOM/CSS manipulations, event effects or animations, AJAX functions and various commonly used plugins.

2. Does jQuery work for both HTML and XML documents?

No

3. What is the use of css() method in jQuery?

The css() method is used to change style property of the selected element.

4. What are events in jQuery?

User actions on a webpage are called events and handling responses to those is called event handling. jQuery provides simple methods for attaching event handlers to selected elements. When an event occurs, the provided function is executed.

5. What is jQuery click event?

jQuery click event happens when we click on an HTML element.
jQuery provides a method click() method that aids to trigger the click event.
For example $(“p”).click() will trigger the click event whenever the elements with paragraph tag is clicked on a browser page.


# React - https://www.interviewbit.com/react-interview-questions/#what-is-jsx

1. What is the virtual DOM? How does react use the virtual DOM to render the UI?

2. What is JSX?

3. Advantages and Limitations of using React?


# WebServices

  https://www.javatpoint.com/web-services-interview-questions
  
  1) What is Web Service?
  2) How does a web service work?
  3) What are the advantages of web services?
  4) What are the different types of web services?

  12) What is RESTful web services?
  13) What are the advantages of RESTful web services?
  14) What is the difference between SOAP and REST web services?
  15) Explain different HTTP methods supported by RESTful web services?

  https://www.educative.io/blog/rest-api-interview-questions#rest

  16) Explain the HTTP request methods supported by REST, and when they are used.

  17) What’s the difference between PUT and POST methods?

  18) Explain what statelessness means in REST.

  19) Mention what are the HTTP methods supported by REST?



# J2EE - Java/J2EE Technologies (JSP, Servlets / filters / Interceptors, JNDI, JMS)

https://www.interviewbit.com/j2ee-interview-questions/

3. What are some of the technologies provided by the J2EE platform?

Java API for XML-Based RPC (JAX-RPC)

Java Server Pages (JSP):

https://www.interviewbit.com/jsp-interview-questions/

1. What is JSP?

2. How does JSP work?

3. Tell me the lifecycle of JSP?

4. What are the types of elements with Java Server Pages (JSP)?

5. What are the various action tags used in JSP?

6. What is the JSP Scriptlet?

Java Servlets:

Enterprise Java Beans (EJB):

J2EE Connector Architecture:

J2EE Deployment API

Java Management Extensions (JMX):

J2EE Authorization Contract for Containers (JACC):

Java API for XML Registries (JAXR): 

Java Message Service (JMS): 

Java Naming and Directory Interface (JNDI):

Java Transaction API (JTA):

Common Object Request Broker Architecture (CORBA): 

JDBC data access API: 






# MicroServices
  
  https://www.interviewbit.com/microservices-interview-questions/

1. What is Microservices?

2. How is Microservices different from monolith?

3. Write main features of Microservices. 

Decoupling , Componentization, Business Capabilities, Team autonomy, Continuous Delivery, Decentralized Governance, Agility

4. For this Microservice application to function we need many components which are described as patterns which are. 
   Can you explain? 

1.Service Discovery (consul,eureka). (**discovery**) 

2.API Gateway (Zuul) ( **Communication**) 

3.Access Token (**JWT Token handled in Zuul gateway**) 

4.Circuit Breaker (**Hystrix**) 

5.Externalized configuration 

6.Exception tracking @Controller Advice AOP) 

7.Log aggregation (@Controller Advice AOP used,logback, spring cloud slueth (provide traceid,spanid) 

8.Health Check API (Spring Boot Actuator)
 
9.Decompose by business capability 

10.Database per service
 
11.Multiple service instances per host


5. Explain me about 12 Factor?

# Spring 

1. What is Spring Framework?

2. What is the main use of Core Container module in Spring framework?

Its main use is to provide Dependency Injection (DI) and Inversion
of control (IOC) features.

3. What is Dependency Injection means?

4. What is Inversion of Control means?

5. What is the use of BeanFactory in Spring framework?

BeanFactory is the main class that helps in implementing Inversion of Control pattern in Spring. It is based on the factory design
pattern. It separates the configuration and dependencies of an application from the rest of application code. Implementations 
of BeanFactory like XmlBeanFactory class are used by applications built with Spring.

5. Spring framework provides what kinds of Dependency Injection mechanism?

Spring framework provides two types of Dependency Injection
mechanism:

Constructor-based Dependency Injection: Spring container can
invoke a class constructor with a number of arguments. This
represents a dependency on other class.

Setter-based Dependency Injection: Spring container can call setter
method on a bean after creating it with a no-argument constructor or
no-argument static factory method to instantiate another bean.


# Spring Boot

1. Spring boot and its features

2. what are all the different features the annotations  @SpringBootApplication  takes care of ? 

2.1 ask functionality of each annotation?

@EnableAutoConfiguration: enable Spring Boot’s auto-configuration mechanism
@ComponentScan: enable @Component scan on the package where the application is located (see the best practices)
@Configuration: allow to register extra beans in the context or import additional configuration classes

**3. You have below mail configuration in property file how do you read these values in springboot ?**
https://www.baeldung.com/configuration-properties-in-spring-boot


You need to need annotations like below

@Configuration   - ** @Configuration so that Spring creates a Spring bean in the application context**
@ConfigurationProperties(prefix = "mail")
public class ConfigProperties {
    
    private String hostName;
    private int port;
    private String from;

    // standard getters and setters
}


#Simple properties
mail.hostname=host@mail.com
mail.port=9000
mail.from=mailer@mail.com


3. How to reload my changes in code without having to restart server?

   This can be achieved using DEV Tools. 

You only need to add devtool dependency in pom.xml and yml file property:

 <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-devtools</artifactId>
        <optional>true</optional>
    </dependency>

4. What is Actuator in Spring Boot?
https://www.baeldung.com/spring-boot-actuators#:~:text=Actuator%20is%20mainly%20used%20to,us%20out%20of%20the%20box.

Actuator is mainly used to expose operational information about the running application — health, metrics, info, dump, env, etc. It uses HTTP endpoints or JMX beans to enable us to interact with it. Thus, the only two available by default are /health and /info.

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>

# Spring Cloud

https://www.javainuse.com/spring/spring-cloud-interview-questions

1.  What does one mean by Service Registration and Discovery? How is it implemented in Spring Cloud?

2.  What does one mean by Load Balancing ? How is it implemented in Spring Cloud?

3.  What is Hystrix? How does it implement Fault Tolerance?


# Hibernate 

https://www.interviewbit.com/hibernate-interview-questions/


1. Why ORM?

2. What is hibernate caching?

3. What is the difference between first level cache and second level cache?

4. Can you explain what is lazy loading in hibernate?

5. Differentiate between get() and load() in Hibernate session

   https://www.interviewbit.com/hibernate-interview-questions/#get()-load()-methods

6. Does Hibernate support Native SQL Queries?

https://www.interviewbit.com/hibernate-interview-questions/#difference-between-setmaxresults()-and-setfetchsize()

Query query = session.createSQLQuery( "select * from interviewbit_employee ibe where ibe.fullName = :fullName")
                   .addEntity(InterviewBitEmployee.class)
                   .setParameter("fullName", "Hibernate"); //named parameters
List result = query.list();


# Maven

https://www.geeksforgeeks.org/maven-lifecycle-and-basic-maven-commands/

1. What is Maven?

Maven is a powerful project management tool that is based on POM (project object model), used for projects build, dependency and documentation. It is a tool that can be used for building and managing any Java-based project. Maven makes the day-to-day work of Java developers easier and helps with the building and running of any Java-based project.

2. Explain maven lifecylce and Steps?

Maven Lifecycle: Below is a representation of the default Maven lifecycle and its 8 steps: Validate, Compile, Test, Package, Integration test, Verify, Install and Deploy.

3. Tell me some of the maven commands?

Maven Commands:  mvn clean ,  mvn install, mvn compile





# MongoDB

https://www.interviewbit.com/mongodb-interview-questions/

1. What are some of the advantages of MongoDB?

MongoDB supports field, range-based, string pattern matching type queries. for searching the data in the database 
MongoDB support primary and secondary index on any fields
MongoDB basically uses JavaScript objects in place of procedures
MongoDB uses a dynamic database schema
MongoDB is very easy to scale up or down
MongoDB has inbuilt support for data partitioning (Sharding)

2. What is a Document in MongoDB?

A Document in MongoDB is an ordered set of keys with associated values. It is represented by a map, hash, or dictionary. 

In JavaScript, documents are represented as objects:

{"greeting" : "Hello world!"}

Complex documents will contain multiple key/value pairs:
{"greeting" : "Hello world!", "views" : 3}

3. What is a Collection in MongoDB?

A collection in MongoDB is a group of documents. If a document is the MongoDB analog of a row in a relational database, then a collection can be thought of as the analog to a table.

4. What are some features of MongoDB?

**Indexing**: It supports generic secondary indexes and provides unique, compound, geospatial, and full-text indexing capabilities as well.

**Aggregation**: It provides an aggregation framework based on the concept of data processing pipelines.

**Special collection and index types**: It supports time-to-live (TTL) collections for data that should expire at a certain time

**File storage**: It supports an easy-to-use protocol for storing large files and file metadata.

**Sharding**: Sharding is the process of splitting data up across machines

5. How to add data in MongoDB?

> db.books.insertOne({"title" : "Start With Why"})

6. How do you Update a Document
Once a document is stored in the database, it can be changed using one of several update methods: updateOne, updateMany, and replaceOne. updateOne and updateMany each takes a filter document as their first parameter and a modifier document, which describes changes to make, as the second parameter.

7. How to perform queries in MongoDB?
db.users.find({"age" : 24})

8. When to use MongoDB?

You should use MongoDB when you are building internet and business applications that need to evolve quickly and scale elegantly. MongoDB is popular with developers of all kinds who are building scalable applications using agile methodologies.

MongoDB is a great choice if one needs to:

Support a rapid iterative development.
Scale to high levels of read and write traffic - MongoDB supports horizontal scaling through Sharding, distributing data across several machines, and facilitating high throughput operations with large sets of data.

Scale your data repository to a massive size.

Evolve the type of deployment as the business changes.

Store, manage and search data with text, geospatial, or time-series dimensions. 

9. Explain the term “Indexing” in MongoDB.

In MongoDB, indexes help in efficiently resolving queries. What an Index does is that it stores a small part of the data set in a form that is easy to traverse. The index stores the value of the specific field or set of fields, ordered by the value of the field as specified in the index. 
MongoDB’s indexes work almost identically to typical relational database indexes.

Indexes look at an ordered list with references to the content. These in turn allow MongoDB to query orders of magnitude faster. To create an index, use the createIndex collection method.

For example:

> db.users.find({"username": "user101"}).explain("executionStats")

Here, executionStats mode helps us understand the effect of using an index to satisfy queries

10. Explain the process of Sharding.

Sharding is the process of splitting data up across machines. We also use the term “partitioning” sometimes to describe this concept. We can store more data and handle more load without requiring larger or more powerful machines, by putting a subset of data on each machine.
In the figure below, RS0 and RS1 are shards. MongoDB’s sharding allows you to create a cluster of many machines (shards) and break up a collection across them, putting a subset of data on each shard. This allows your application to grow beyond the resource limits of a standalone server or replica set.
# AWS

1. List different types of Cloud Services.

Software as a Service (SaaS) Platform as a Service (PaaS) Infrastructure as a Service (IaaS) Data as a Service (DaaS)

2. List some of the PAAS Services in AWS?

Amazon RDS, AWS Lambda, Elastic BeanStalk, EKS

2. What do you understand by VPC?


3. Define and explain the three basic types of cloud services and the AWS products that are built based on them? 

The three basic types of cloud services are:

Computing Storage Networking Here are some of the AWS products that are built based on the three cloud service types:

Computing - These include EC2, Elastic Beanstalk, Lambda, Auto-Scaling, and Lightsat.

Storage - These include S3, Glacier, Elastic Block Storage, Elastic File System. Networking - These include VPC, Amazon CloudFront, Route53

4. Name and explain some security products and features available in VPC? Here is a selection of security products and features:
Security groups - This acts as a firewall for the EC2 instances, controlling inbound and outbound traffic at the instance level.

Network access control lists - It acts as a firewall for the subnets, controlling inbound and outbound traffic at the subnet level.

Flow logs - These capture the inbound and outbound traffic from the network interfaces in your VPC.

5. Explain what S3 is?

S3 stands for Simple Storage Service. You can use the S3 interface to store and retrieve any amount of data, at any time and from anywhere on the web. For S3, the payment model is “pay as you go

6. What are the Storage Classes available in Amazon S3?
Storage Classes available with Amazon S3 are:

Amazon S3 Standard 
Amazon S3 Standard-Infrequent Access 
Amazon S3 Reduced Redundancy Storage 
Amazon Glacier

7. What are the differences between NAT Gateways and NAT Instances? https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-comparison.html

8. What are the different types of load balancers in AWS?
There are three types of load balancers that are supported by Elastic Load Balancing:

Application Load Balancer Network Load Balancer Classic Load Balancer

9. What is the difference between EBS and Instance Store? https://medium.com/awesome-cloud/aws-difference-between-ebs-and-instance-store-f030c4407387
EBS volume is network attached drive which results in slow performance but data is persistent meaning even if you reboot the instance data will be there.

Instance store instance store provides temporary block-level storage for your instance. This storage is located on disks that are physically attached to the host computer.


# CI/CD

CI/CD 

Build and Deployment using Docker 

Jenkin Pipeline 

Blue Green Deployment 

Basics of Docker Image 


https://www.qfles.com/interview-question/ci-cd-pipeline-interview-questions

1. What is CI/CD Pipeline? Why to use it? When to use it?

2. What is difference between Continuous Deployment and Continuous Delivery?

Continuous Deployment and Continuous Delivery are two different processes.

Continuous Deployment - refers a system that allows deployment of every new changes that comes in source code from a developer.
Continuous Delivery - refers the automation of entire software release process.

3. What do you understand by fully automated CI/CD (Continuous Deployment) Pipeline?

A fully automated pipeline is one, that provides the capability to deploy new developer changes to production or any non-production environment with seamless experience and without human intervention. A fully automated pipeline may consist of many stages as below. Once developer commits the code changes then no human intervention is required.

Commit new changes - Developer commits new code changes to source code manager.
Build - Latest changes are build and artifacts are created on server.
Tests - Unit Tests or Integration testing is performed on server.
Deploy - The Latest build version is deployed.

3. What different CI/CD tools do you know?

Jenkins (open source tool), MS Azure DevOps, Microsoft VSTS, Bamboo, GitLab, Codeship, Codefresh, TeamCity


4. What do you understand from Pipeline as Code?

Pipelines as code means, The configuration of build, test, release and infrastructure pipelines is managed via code that should be placed under some source control. Pipeline as code can be reused with other components. This code perform all activities of pipeline jobs like build, test and deploy in an automated manner. Azure Resource Manager templates (ARM templates) in Azure is the common example of Pipeline as Code.


# Shell Programming

https://www.interviewbit.com/shell-scripting-interview-questions/

# Angular2 

https://www.simplilearn.com/angular2-interview-questions-and-answers-article


**1. What’s the difference between Angular JS and Angular 2?**

This is one of the most frequently asked Angular 2 interview questions. Angular 2 is a complete rewrite of Angular JS. Angular 2 is geared more towards developing mobile applications.

**2.  What are the main advantages of Angular 2?**

Mobile-Friendly: Angular 2 was created with the mobile app industry in mind.

Browser Compatibility: Angular 2 supports Internet Explorer 9, 10, 11, Firefox, Chrome, Safari, Android 4.1, as well as Microsoft Edge.

Cross-Platform Flexibility: When using Angular 2, developers can design applications that can run on desktop systems, Android-based devices, iOS-based devices, etc.

High Performance: Angular2 uses a highly optimized superset of JavaScript that makes both the app and website load faster. Additionally, Angular2’s new component router results in faster loads.

Code Generation: Templates are turned into code that's highly optimized for today's JavaScript virtual machines. This gives the developer all of the benefits of hand-written code, but with a framework’s productivity.

Cost-Effective: And of course, Angular is open source, so the price is right!

**3.  The main components are:**

Component- Brings the modules together
Metadata- Adds more data to the Angular JS class
Modules- Breaks up the application into logical pieces of code, each module performing a single task
Service- Creates a component that can be shared across the whole application
Templates- Defines an Angular JS application’s views

**4. What’s an EventEmitter?**

It’s a class in the Angular framework that emits custom events.

**5. What’s a Directive?**

Directives add behavior to existing DOM elements. They design reusable components.

**6. Explain Routing.**

Routing aids in directing users to different pages depending on what option they chose on the main page. Therefore, the required Angular Component that gets rendered to the user is determined by whatever option they chose.

**7. Describe Lazy Loading.**

This is a technique where, instead of an entire web page being loaded and given to the user in one shot, only the wanted section gets loaded in, with the rest of content delayed until needed, if at all

**8. What’s a Pipe?**

Pipes edit, transform and format the data within the template. Bottom line, pipes takes input data and transforms it into output into something that we want.

**9. How do you handle Angular application errors?**

All Angular applications have an error handling option. Just include the ReactJS catch library, then use the catch function. The catch function, in turn, contains a link that sends you to the Error Handler function. When in the Error Handler Function, you send the error in question to the console, while also sending the error back to the main program in order to assure continued operation of the main program.

Once this is all in place, whenever an error arises in the future, it’ll be redirected to the browser’s error console.

**10. Can you convert a string into a date?**

This is what the syntax looks like:

<div>

 The date of this Tutorial is {{newdate | date:"MM/dd/yy"}}

</div>


# Android

https://www.interviewbit.com/android-interview-questions/

1. What is an activity?

2. What is a service in Android?

3. Differentiate Activities from Services.

4. 

# Linux Commands

https://www.edureka.co/blog/interview-questions/linux-interview-questions-for-beginners/


# Big Data Architect 

https://svrtechnologies.com/best-big-data-architect-interview-questions-and-answers/

1. Do you have any Big Data experience? If so, please share it with us?

2. Define Big Data And Explain The Five Vs of Big Data?

3. How is big data analysis helpful in increasing business revenue?

4. Explain Structured and Unstructured data with example.

5. How would you transform unstructured data into structured data?

6. How do you approach data preparation?

7. How do you define good data? Do you prefer good data or good models? Why ? 

8. Explain the steps to be followed to deploy a Big Data solution?

9. What is Hadoop and its components?

10. Why do we need Hadoop for Big Data Analytics?

11. Explain some important features of Hadoop?

12. What are the common input formats in Hadoop?

13. Name the different commands for starting up and shutting down Hadoop Daemons?

14. What are the different configuration files in Hadoop?

15. What is MapReduce?

16. How is NFS different from HDFS?

17. Define and describe the term FSCK?

# Spark

https://www.interviewbit.com/spark-interview-questions/


# oracle

https://www.besanttechnologies.com/oracle-interview-questions-and-answers

1. What is a view.

2. What is diff b/w views and materialised views?

Views are generally used when data is to be accessed infrequently and data in table get updated on frequent basis. On other hand Materialized Views are used when data is to be accessed frequently and data in table not get updated on frequent basis.

7) What is bulk copy or BCP in Oracle?

Bulk copy or BCP in Oracle, is used to import or export data from tables and views but it does not copy structure of same data.

The main advantage of BCP is fast mechanism for coping data and you can also take the backup of data easily.


3. What is an index.

4. Diff b/w unique and primary key constraints 

5. Diff b/w truncate and delete

6. What is joins and different types of joins

7. What is a sub query? 

8. What is a primary and foreign keys.

# Maven - https://www.interviewbit.com/maven-interview-questions/

 1. How can you skip running the tests for a particular project?

mvn install -DskipTests

2. How does Maven work?

Maven works in three steps:

Reading the pom.xml file is the first step.

The dependencies mentioned in pom.xml are then downloaded from the central repository into the local repository.

Finally, it builds and generates a report based on the requirements, as well as handles life cycles, phases, goals, plugins, and other tasks.

# Struts - https://www.javatpoint.com/struts-interview-questions

Good - https://www.softwaretestinghelp.com/struts-interview-questions/ 

1. What is MVC?

2. What is interceptor?

Interceptor is an object i.e. invoked at preprocessing and postprocessing of a request. It is pluggable.

3. 8) What is ActionContext?

ActionContext is a container in which action is executed. It is unique per thread. More details...


# Redis - https://www.javatpoint.com/redis-interview-questions-and-answers

1. How is Redis different from other databases?

Redis is a NoSQL, Opensource, in-memory data-structure store. It follows the principle of key-value store.

2. How to interect with Redis?

After the installation of the server you can run the Redis Client provided by redis installation or you can open the command prompt and use the following command:

redis-cli  

3. Explain the Replication Features of Redis?

Replication is important in order to archive high level of availability in big data systems. The data needs to be replicated at n number of places. This follows the master-slave approach where the master copy is maintained by master-slave and replicated to n other nodes.


