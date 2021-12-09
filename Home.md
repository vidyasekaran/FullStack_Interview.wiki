# JAVA Questions

Java 8 features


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

1. What is the main use of Core Container module in Spring framework?

Its main use is to provide Dependency Injection (DI) and Inversion
of control (IOC) features.

2. What is Dependency Injection means?

3. What is Inversion of Control means?

4. What is the use of BeanFactory in Spring framework?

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

2. What is the function of using @SpringBootApplication Annotation

@SpringBootApplication // same as @Configuration @EnableAutoConfiguration @ComponentScan

3. How to reload my changes on Spring Boot without having to restart server?
   This can be achieved using DEV Tools. 

4. What is Actuator in Spring Boot?

Spring boot actuator is one of the important feature in spring boot framework. Spring boot actuator helps you to access the current state of the running application in production environment.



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


