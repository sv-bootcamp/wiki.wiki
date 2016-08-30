# REST API with Swagger in Nodejs

## REST API

> REST(representational state transfer) is an architectural style used for web development. Systems and sites designed using this style aim for fast performance, reliability and the ability to scale. 

### Features
* **Uniform Interface** : separates client from servers. For example, HTTP + JSON can cover almost all kinds of client
* **Statelesss** : there is no context, then implementation getting simple.
* **Cacheable** : improve performance and scalability
* **Self-descriptiveness** : each message clearly represents how to process the message
* **Layered system** : able to build server with multiple layered system.

### How does it work?

REST API is composed of three concepts: Resource, Method, and Message.
For example, if you want to 

    "Create user that nickname is Patrick"

In this case

* Resource : User
* Method : Create
* Message : nickname is Patrick 

### HTTP Method

* POST : means Create
* GET : means Select
* PUT : means Update
* DELETE : means Delete

### Idempotence

> The property of certain operations, that can be applied multiple times without changing the result beyond the initial application.

HTTP Methods are idempotent except POST.
Basically, REST API is stateless, so there is a transaction issue.

### Resource

* use noun
* use plural rather than singular
* simple is best. Make it less than 2 depth.

### References

* [**wikipedia**](https://en.wikipedia.org/wiki/Representational_state_transfer)
* [**what is restapi**](http://bcho.tistory.com/953)
* [**Idempotent**](https://www.infoq.com/news/2013/04/idempotent)
* [**RESTFUL API1**](http://bcho.tistory.com/953)
* [**RESTFUL API2**](http://bcho.tistory.com/954)
* [**RESTFUL API3**](http://bcho.tistory.com/955)

## Swagger

> Swagger is a simple and powerful representation of RESTful API.


### OPEN API Initiative

The Open API Initiative ([OAI](https://openapis.org/)) was created by a consortium of industry experts to standardize how to describe REST API. **The swagger specification is directly based on this open spec.**


### Swagger

The Swagger is a formal specification surrounded by a large ecosystem of tools

### Approach
There are two way to take advantage of Swagger

* **Top-down approach, or design-first** : Using swagger to design API before write any actualy code.
* **Bottom-up approach, or code-first** : after write the code, using swagger to document the API.

**code-first approach** is much easier, but this can make the API difficult to understand.
**designed-first approach** is actually make more cleaner code.  

### Tutorials
- https://scotch.io/tutorials/speed-up-your-restful-api-development-in-node-js-with-swagger
- http://robferguson.org/2015/06/06/build-your-microservices-api-with-swagger/



### References
- [**OPEN API specification**](https://github.com/OAI/OpenAPI-Specification)
- [**swagger api**](https://github.com/swagger-api/swagger.io/blob/wordpress//home.md)
- [**why swagger**](https://blog.readme.io/what-is-swagger-and-why-it-matters/)




