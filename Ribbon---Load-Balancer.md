Ribbon - Client Side Load Balancer

Client Vs Server Side Load Balancer 

- Responsibilty of the client to call particular server due to microservice architecture and eureka service discover and registry we can get information which is up and running.
- Server side load balancer is server only will take care not suitable for Microservices.
- Netflox Ribbon
- @LoadBalancer under restTemplate
- Load Balancer Algorithms 
 -- Round Robin
 -- Least Connection
- @RibbonClient
