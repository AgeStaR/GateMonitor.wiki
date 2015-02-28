## Java backend Architecture and technologies
![](http://i011.radikal.ru/1502/12/9269a4fce60c.png)
* the first layer is the REST support implemented with Jersey, has the role of a facade and delegates the logic to the business layer
* the business layer is where the logic happens
* the data access layer is where the communcation with the pesistence storage takes place

### Jersey
The Jersey RESTful Web Services framework is open source, production quality, framework for developing RESTful Web Services in Java that provides support for JAX-RS APIs and serves as a JAX-RS (JSR 311 & JSR 339) Reference Implementation.

### Spring 
The Spring Framework provides a comprehensive programming and configuration model for modern Java-based enterprise applications - on any kind of deployment platform. A key element of Spring is infrastructural support at the application level: Spring focuses on the "plumbing" of enterprise applications so that teams can focus on application-level business logic, without unnecessary ties to specific deployment environments. 

### Hibernate
Hibernate an open source Java persistence framework project. Perform powerful object relational mapping and query databases using HQL and SQL.