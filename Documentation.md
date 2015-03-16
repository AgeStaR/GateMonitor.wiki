## Java backend Architecture and technologies
> ![](http://i011.radikal.ru/1502/12/9269a4fce60c.png)
> Layers overview
* the first layer is the [REST](https://ru.wikipedia.org/wiki/REST) support implemented with Jersey, has the role of a facade and delegates the logic to the business layer
* the business layer is where the logic happens
* the data access layer is where the communcation with the persistence storage takes place
* Tomcat7 is a web container uses for managing the lifecircle of the web application
* PostgreSQL database uses for long-term storing data 
* Rest client sends HTTP requests to the first layer

## Libraries:

### [Jersey](https://jersey.java.net/)
The Jersey RESTful Web Services framework is open source, production quality, framework for developing RESTful Web Services in Java that provides support for JAX-RS APIs and serves as a JAX-RS (JSR 311 & JSR 339) Reference Implementation.

### [Spring](https://ru.wikipedia.org/wiki/Spring_Framework) 
The Spring Framework provides a comprehensive programming and configuration model for modern Java-based enterprise applications - on any kind of deployment platform.

### [Hibernate](http://hibernate.org/)
Hibernate an open source Java persistence framework project. Perform powerful object relational mapping and query databases using [HQL](http://www.tutorialspoint.com/hibernate/hibernate_query_language.htm) and SQL.

### [WebSocket](https://ru.wikipedia.org/wiki/WebSocket)
WebSocket is a protocol which allows for communication between the client and the server/endpoint using a single TCP connection. Sounds a bit like http doesn’t it? The advantage WebSocket has over [HTTP](https://ru.wikipedia.org/wiki/HTTP) is that the protocol is full-duplex (allows for simultaneous two-way communcation) and it’s header is much smaller than that of a HTTP header, allowing for more efficient communcation even over small packets of data.

## [AngularJS](https://angularjs.org/)
AngularJS is a structural framework for dynamic web apps. It lets you use [HTML](https://ru.wikipedia.org/wiki/HTML) as your template language and lets you extend HTML's syntax to express your application's components clearly and succinctly. Angular's data binding and dependency injection eliminate much of the code you would otherwise have to write. And it all happens within the browser, making it an ideal partner with any server technology.