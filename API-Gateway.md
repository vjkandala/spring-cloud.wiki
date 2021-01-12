Spring cloud gateway : 

https://www.youtube.com/watch?v=vATi6Rbc06E

* Security
* Auditing
* Routing
* Load Balancer
* Protocal Translation

DrawBacks :

* High availibility - One Point Failure
* Latency - Increase time between client and Microservice due to new layer Introduced
* Complexity - Security Mapping

Zuul - API Gateway 


* @EnableZuulProxy
* application.properties
* * zuul.routes.<service-name>.url = http://localhost:8080/
* Zuul Filter : Pre, Post, Error,route and custom
* Pre -> Route -> Post 
* class pre extends ZuulFilter - 
* * Methods like filterOrder, filterType, ShouldFilter and run()

