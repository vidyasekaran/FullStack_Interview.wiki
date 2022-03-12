Interview questions ...

https://hackr.io/blog/java-interview-questions

# **1. Oops, ooad knowledge.**

Explain oops concepts

Coding test : Please show example of Overloading and Overriding via sample coding.

# Explain Oops-Abstraction,encapsulation, inheritance, polymorphism. How do u achieve these in java?

Ooad-association ( relationship between 2 class, association can be 1 -1, 1 to many, many to one, many to many, 

aggregation( has-a, bank,employee, both entities survive individually ) 

composition (part-of, body-heart, restricted form of aggregation, represents part of relationship  both objects depend on each other like car,engine, one cannot exist without other. Library, books.

# **2. Dp working knowledge ?**


# Explain Solid principles and how do you implement in java

open close (open for extension closed for modification; override and modify behaviour or pass initial parameter during startup and extend its functionaliy), 

liskov sub(derived type tube substituted for base types, sub class to behave someway as super class, 

interface seg (dont force unnecessary method implementation- create pdf report and excel report instead of 1), 

dep inversion ( depend abstraction- depend on abstract not concrete, design such a way all modules can be separated from each other using abstract layer to bind them together ex: bean configuration in spring, dependences are externally managed thru XML) 

# **3. Java basic and advanced**

**Explain me about break and continue keyword?**

for(int i=0;i<10;i++)
   {
     if(i>5)
     break; // continue;
    System.out.println("Value of i is :"+i);
  }

**Synchronise keyword usage** 

**How do you create thread, how do you execute thread in java 8**

**Diff b/w hashcode and equals method - 
What if If two Objects are equal, according to the equals(Object) method, 
then hashCode() method must produce the same Integer on each of the two Objects.**

**final keyword in variable,method and class.**

**You are pulling complete data from 2 tables Employee and Bank detail to process 
this which collection do u use and how do you process this data**

**You have Aadhar number and detail of complete detail of person. somebody enter Aadhar 
Then you need to display person detail which collection you use and how you process this?**

——————————

**Please explain what do you mean by an Abstract class and an Abstract method?**

abstract class in Java is a class that can't be instantiated

Also, an abstract method name is followed by the abstract keyword. 

Any concrete subclass that extends the abstract class must provide an 
implementation for abstract methods.

**How is an Abstract class different from an Interface?**

Method overloading and overriding with example 

**Final, finally and finalize same? **


How does the throw keyword differ from the throws keyword?

Could you explain various types of Exceptions in Java? Also, tell us about the different ways of handling them.

Checked Exceptions  And unChecked Exceptions

Exceptions in Java are handled in two ways:

Declaring the throws keyword - public void add() throws Exception

Using try catch

Explain exception propagation?

**How do you make a thread in Java? Give examples**. 
Extends thread and implements runnable


String immutability explain

Coding Sample : Concat a string and ask candidate what happens when you do this?
Coding sample : Provide a string like below and ask logic to find number of words?

String str ="English is the most widely spoken language in the world";

**What is String Pool in Java?**

**Tell me some of the classes in collections framework**

Following are the various constituents of the collections framework:

Classes – Array List, Linked List, Lists, and Vector

Interfaces – Collection, List, Map, Queue, Set, Sorted Map, and Sorted Set

Maps – HashMap, HashTable, LinkedHashMap, and TreeMap

Queues – Priority Queue

Sets – Hash Set, Linked Hash Set, and Tree Set

Coding Sample : Store department and all students registered in that department in java collection?

**Please explain the various types of garbage collectors in Java?**

Serial Garbage Collector–

Parallel Garbage Collector – 

CMS Garbage Collector–

G1 Garbage Collector –

What do you understand by Synchronization in Java? What is its most significant disadvantage?

Answer: If several threads try to access a single block of code, then there is an increased chance of producing inaccurate results. Synchronization is used to prevent this.

Note: It is recommended to avoid implementing synchronization for all methods. This is because when only one thread can access the synchronized code, the next thread needs to wait. Consequently, it results in slower performance of the program.

# **Java8**

1.Functional programming

2.Lambda expressions.

3.Stream api.

4.Optional class to avoid nullpointers.

5.Default methods in interfaces.

6.Static methods in interfaces.

6.Type inference used in lambda and method reference.

7.Async operation - CompletableFuture future.

8. Garbage collector in Java 8


# **4. Working knowledge on J2EE skills**

List of basic J2EE developer skills

JavaServer Pages (JSP) and servlets - JSP Working and Lifecycle of JSP?

Web frameworks (e.g., Struts and Spring) - 

What do you mean by IoC (Inversion of Control) Container? https://www.interviewbit.com/spring-interview-questions/

 The Spring container uses Dependency Injection (DI) for managing the application components by creating objects, wiring them together along with configuring and managing their overall life cycles. The instructions for the spring container to do the tasks can be provided either by XML configuration, Java annotations, or Java code.

What do you understand by Dependency Injection? https://www.interviewbit.com/spring-interview-questions/

The main idea in Dependency Injection is that you don’t have to create your objects but you just have to describe how they should be created.

The components and services need not be connected by us in the code directly. We have to describe which services are needed by which components in the configuration file. The IoC container present in Spring will wire them up together.

Service-oriented architecture/web services (SOAP/REST)

Explain REST

Diff bw rest and soap

Web technologies like HTML, CSS, JavaScript, and JQuery.

Markup languages like XML and JSON.

Object-oriented programming (OOP) concepts and patterns - Explain the patterns used?

# **5. Spring MVC Framework working knowledge**

How Spring MVC Framework works? How HTTP Request is processed?

Read more: https://javarevisited.blogspot.com/2017/06/how-spring-mvc-framework-works-web-flow.html#ixzz7Jcn3Lfzh


# **6. Hands on Springboot**

## 1. Spring boot and its features

a. Create Standalone Spring applications.

b. Embedded Tomcat,Jetty.

c. Provide Opinionated 'starter' dependencies to simplify your build configuration.

d. Automatically configure Spring and 3rd party libraries whenever possible.

e. Provide production-ready features such as metrics, auditing, health checks. You can choose to manage and monitor your application by using HTTP endpoints or with JMX. The recommended way to enable the features is to add a dependency on the spring-boot-starter-actuator ‘Starter’.


## 2. what are all the different features the annotations @SpringBootApplication takes care of ?

### 2.1 ask functionality of each annotation?

@EnableAutoConfiguration: enable Spring Boot’s auto-configuration mechanism 

@ComponentScan: enable @Component scan on the package where the application is located (see the best practices) 

@Configuration: allow to register extra beans in the context or import additional configuration classes

## 3. You have below mail configuration in property file how do you read these values in springboot ? https://www.baeldung.com/configuration-properties-in-spring-boot

You need to need annotations like below

@Configuration - ** @Configuration so that Spring creates a Spring bean in the application context** @ConfigurationProperties(prefix = "mail") public class ConfigProperties {

private String hostName;
private int port;
private String from;

// standard getters and setters
}

#Simple properties 
mail.hostname=host@mail.com 

mail.port=9000 

mail.from=mailer@mail.com

## 4. How to reload my changes in code without having to restart server?

This can be achieved using DEV Tools.

You only need to add devtool dependency in pom.xml and yml file property:

org.springframework.boot spring-boot-devtools true
What is Actuator in Spring Boot? https://www.baeldung.com/spring-boot-actuators#:~:text=Actuator%20is%20mainly%20used%20to,us%20out%20of%20the%20box.
Actuator is mainly used to expose operational information about the running application — health, metrics, info, dump, env, etc. It uses HTTP endpoints or JMX beans to enable us to interact with it. Thus, the only two available by default are /health and /info.

org.springframework.boot spring-boot-starter-actuator


## 5. You need to execute a select statement and fetch records from a Database using hibernate. How do you go about doing this I spring boot and hibernate /jpa ##

## Tell me the complete config required?

https://howtodoinjava.com/spring-boot2/hibernate-configuration-example/

maven pom.xml dependencies? 
JPA entity classes and annotation?
Create JPA Repository?
application.properties configuration

# **7. Realtime working on Microservices and SpringCloud**

--Any starter dependencies in pom.xml ex : spring-cloud-starter-netflix-eureka-client

--Any configuration required in application.yml

--Any annotations used? for eureka client @EnableEurekaClient

## What is Spring Cloud?
https://spring.io/projects/spring-cloud

Spring Cloud provides tools for developers to quickly build some of the common patterns in distributed systems (e.g. configuration management, service discovery, circuit breakers, intelligent routing, micro-proxy, control bus, one-time tokens, global locks, leadership election, distributed sessions, cluster state). Coordination of distributed systems leads to boiler plate patterns, and using Spring Cloud developers can quickly stand up services and applications that implement those patterns. 

## Explain Microservices Architecture? / Diff b/w Microservices Archi  and Monolith?

## Microservices pattern - APIGateway / Circuit Breaker/ 

https://microservices.io/patterns/microservices.html

## Role of Eureka Server in microservices architecture?  Where does microservices register? 

## Role of Zuul gateway service?


Is there any provision to view all these services? 

-- 1.4 Status Page and Health Indicator

-- The status page and health indicators for a Eureka instance default to /info and /health respectively, which are the default locations of useful endpoints in a Spring Boot Actuator application.

--application.yml. 

eureka:
  client:
    serviceUrl:
    defaultZone: http://localhost:8761/eureka/
  instance:
    statusPageUrlPath: ${server.servletPath}/info
    healthCheckUrlPath: ${server.servletPath}/health


**Scenario**

## How does the client of a service - the API gateway or another service - discover the location of a service instance?

Client Side Discovery - When making a request to a service, the client obtains the location of a service instance by querying a Service Registry, which knows the locations of all service instances.
https://microservices.io/patterns/**client-side-discovery.html**

Server Side Discovery - When making a request to a service, the client makes a request via a router (a.k.a load balancer) that runs at a well known location. The router queries a service registry, which might be built into the router, and forwards the request to an available service instance.
https://microservices.io/patterns/**server-side-discovery.html**

## how do you pro grammatically list all the micro services? https://www.studytonight.com/post/service-discovery-using-eureka-in-spring-microservices

Below is client side service discovery

   @Autowired
   DiscoveryClient discoveryClient;
   @RequestMapping("name")
   public String getMicroserviceName()
   {
      List<ServiceInstance> list =
                             discoveryClient.getInstances("Micro2");

      //Iterate the list to get all microservice detail

      ServiceInstance service2 = list.get(0);
      URI micro2URI = service2.getUri();
      String micro2Response = new
                       RestTemplate().postForObject(micro2URI +
                       "/micro2/name", null, String.class);
      return "micro1 : " + micro2Response;
   }


You have a service name with that how to you access another microservice? 

Service Discovery: Eureka Clients - https://cloud.spring.io/spring-cloud-netflix/multi/multi__service_discovery_eureka_clients.html

@Autowired
   DiscoveryClient discoveryClient;
   @RequestMapping("name")
   public String getMicroserviceName()
   {
      List<ServiceInstance> list =
                             discoveryClient.getInstances("Micro2");
      ServiceInstance service2 = list.get(0);
      URI micro2URI = service2.getUri();
      String micro2Response = new
                       RestTemplate().postForObject(micro2URI +
                       "/micro2/name", null, String.class);
      return "micro1 : " + micro2Response;
   }


You are invoking a chain of microservices and one of the microservices is down? how to tackle this?


# **8.Html,css,bootstrap,typescript strong knowledge.**

Advantages of using CSS

How to include CSS in webpage

Diff types of selectors in Css

Bootstrap version,
Advantages of bootstrap,
Bootstrap grid system,
Bootstrap button group,

How typescript is different from javascript.

Typescript any and when to use?

Diff between html and html5


# **9. Working knowledge JS. & ES6**

Js is dynamically typed ex: type of variable is checked during runtime.

How do u include js in html - script tag.

How do u empty an array in js

var arraylist=['a','b']
arraylist=[]

Why use typeof keyword

What is fuction hoisting 

What is implicit coercion?

# **10. Working knowledge of Angular2+**

https://www.interviewbit.com/angular-interview-questions/


1. Why were client-side frameworks like Angular introduced?

For applications that use complex logic, developers had to put in extra effort to maintain separation of concerns for the app. Also, jQuery did not provide facilities for data handling across views.

2. How does an Angular application work?
https://www.interviewbit.com/angular-interview-questions/

3. Explain Components, Modules and Services in Angular

4. Explain me about pipes?

5. Steps for creating a service in angular?

6. angular 2 hooks?


# **11. Working knowledge of Mysql, Postrgres and MongoDB?**

https://www.interviewbit.com/mongodb-interview-questions/

What is mongodb? 

 What is a Document in MongoDB? A Document in MongoDB is an ordered set of keys with associated values. 
Document is analogus to row in a DB

What is a Collection in MongoDB? 

A collection in MongoDB is a group of documents. If a document is the MongoDB analog of a row in a relational database, then a collection can be thought of as the analog to a table.

----------

## Misc

# **4. Real time working java**

### **Add 2 numbers stored as string in java**

String a="21";
String b="54";

String result;
try{
 int value = Integer.parseInt(a)+ Integer.parseInt(b);
 result = String. valueOf(value) ;
}catch(NumberFormatException ex){
 //either a or b is not a number
 result = "Invalid input";
}

### Split a line in java 

public class SplitExample {
   public static void main(String[] args) {
      String str = "Hi how are you welcome to Tutorialspoint";
      String words[] = str.split(" ");
      for(String token : words) {
         System.out.println(token);
      }
   }
}


### **Program to check if the given string is a palindrome**

### **Program for string reversal without using inbuilt function**

char charArray[] = input.toCharArray();

System.out.println("Reversed String -> ");

for(int i = charArray.length-1;i>=0; i--)
{

System.out.print(charArray[i]);

}

### **Number of words in a line.**

String str = "geekss for geekss";

String[] arrOfStr = str.split(" ");
 
for (String a : arrOfStr)

System.out.println(a);
    

### **number of characters or occurrence of a character in line.**


### **Program to delete duplicate from an array**

Add to set 

ArrayList duplicate = new ArrayList();

duplicate.add(5);

duplicate.add(7);

duplicate.add(1);

Set <Integer> withoutDuplicates = new LinkedHashSet<Integer>(duplicate)


### **Program to swap two numbers**



# **5. Handson jsp,servlet,struts**

### Jsp working  

### Life cycle of jsp jspinit,jspservice, jspdestroy

### Directive elements ( define page element %@ page, include, tagline 

The jsp directives are messages that tells the web container how to translate a JSP page into the corresponding servlet.

There are three types of directives:

**page directive  : The page directive defines attributes that apply to an entire JSP page.**

like import we have many attributes such as contentType, buffer, errorPage

**<%@ page import="java.util.Date" %>**
**Today is: <%= new Date() %>**


**include directive  - The include directive is used to include the contents of any resource it may be jsp file, html file or text file.**

**<%@ include file="header.html" %>**
  
**Today is: <%= java.util.Calendar.getInstance().getTime() %>**
  
**</body>**


**taglib directive - The JSP taglib directive is used to define a tag library that defines many tags. We use the TLD (Tag Library Descriptor) file to define the tags.**

**<%@ taglib uri="http://www.javatpoint.com/tags" prefix="mytag" %>**
  
**<mytag:currentDate/>**


Action elements (jsp:usebean, get/setproperty)

Script elements (scriplet <% expression <%=, declare instance variables <%!


# **6. Exp mvc,struts,jboss/was**
Exp mvc 
Diff 

# **7. Work know Rest and soap**
Diff bw rest and soap



# **10. SQL cmd queries**

Syntax select , insert  update

How /why do u use joins in tables.

Use of index

# **Seniors**

Tell me some of the design patterns used?

how do you perform code review?

mentor and guide team? any experience?