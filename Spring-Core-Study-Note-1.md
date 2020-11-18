# Spring
**Open Source Java Platform**
1. Popular among developers
2. Open source
3. Lightweight, when it comes to size and transparency
4. Support all Java applications, easy to use and promote good programming practices <br />

## Benefits
> * POJO Based
> * Modular
> * Integration with Existing Frameworks
> * Testability
> * Web MVC
> * Central Exception Handling
> * Lightweight
> * Transaction Management

## Architecture
![Spring Architecture](https://www.tutorialspoint.com/spring/images/spring_architecture.png) <br />

***
**Core Container Layer**
* Core Module: Inverse of Control, Dependency Injection
* Bean Module: BeanFactory (Sophisticated Implementation of the Factory Pattern)
* Context Module: Medium to Access Any Objects Defined and Configured, ApplicationContext
* SpEL Module: Powerful Expression Language (Querying and Manipulating an Object Graph at Runtime)

**Data Access/Integration Layer**
* JDBC Module: JDBC-abstraction Layer => Remove Need for Tedious JDBC Related Coding
* ORM Module: Integration Layer => Object-relational Mapping APIs (JPA, JDO, Hibernate and iBatis)
* OXM Module: Abstraction Layer => Object/XML Mapping Implementations (JAXB, Castor, XMLBeans, JiBX and XStream) 
* JMS Module: Features for Producing and Consuming Messages
* Transaction Module: Programmatic and Declarative Transaction Management (Classes Implement Special Interfaces and POJOs)

**Web Layer**
* Web Module: Basic Web-oriented Integration (Multipart File-upload, Initialization of the IOC Container Using Servlet Listeners and a Web-oriented Application Context
* Web-MVC Module: Spring Model-View-Controller (MVC) Implementation for Web Applications
* Web-Socket Module: WebSocket-based, Two-way Communication (Between Client and Server)
* Web-Portlet Module: MVC Implementation (Portlet Environment and Mirrors the Functionality of Web-Servlet Module)

**Miscellaneous Layer**
* AOP Module: Aspect-oriented Programming Implementation (Method-interceptors and Pointcuts, Decouple Code Cleaning)
* Aspects Module: Integration with AspectJ => Powerful and Mature AOP Framework
* Instrumentation Module: Class Instrumentation Support, Class Loader Implementations
* Messaging Module: STOMP as the WebSocket Sub-protocol, Annotation Programming Model for Routing and Processing STOMP Messages from WebSocket Clients
* Test Module: Testing of Spring Components with JUnit or TestNG Frameworks


