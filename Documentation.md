## Java backend Architecture and technologies
![](http://i011.radikal.ru/1502/12/9269a4fce60c.png)
* the first layer is the REST support implemented with Jersey, has the role of a facade and delegates the logic to the business layer
* the business layer is where the logic happens
* the data access layer is where the communcation with the pesistence storage (in our case the MySql database) takes place
