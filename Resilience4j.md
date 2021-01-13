Resilience4j

https://www.youtube.com/watch?v=Z_viIJSGXJw&list=PLq3uEqRnr_2GlhVSqltfLtpO8GF4VIICY&index=1

- it is lightweight fault tolerance library inspired by netflix hystrix but designed for functional programming 

- it uses vavr only - https://docs.vavr.io/

- Provides higher order functions to enhance functional interface, lambda expression or method references 

  - circuit breaker

		uses a ring bit buffer in the closed state to store the success(0) or fail(1) state
		
		Closed(No Issues), OPen(not responded) and Half open(Responding to limited number of calls)
		
	@CircuitBreaker(name="service1",fallbackMethod="ABC")

    customise in application.properties file as below

    resilience4j.circuitbreaker: 
 
		instances:
			service1:
				registerHealthIndicator: true
				ringBufferSizeinCloseState: 5
				ringBufferSizeinopenState: 3
				ringBufferSizeinhalfOpenState : 3
				waitDurationInOpenState: 50s
				eventconsumerBufferSize:10
  
  - retry - number of times call made to 3rd party to check if its health is good or not
  
  resilience4j.rateLimiter: 
 
		instances:
			service1:
				maxRetryAttempts: 5
				waitDuration:10000
  
  
  - Rate limiter - to control rate of traffic sent or recieved by a network interface controller and DOS attacks  
  
	resilience4j.rateLimiter: 
		instances:
			service1:
				limitforperiod:10
				limitRefreshPeriod:10000
				timeoutduration:500ms
  
  - bulkhead - To limit the number of concurrent executions 	
  
		Two types of Bulkhead
		
		a. Semaphore : Minimize number of concurrent execution
		
			resilience4j.bulkhead: 
				instances:
					service1:
						maxThreadPoolSize:10ms
						maxConcurrentCall:30
						
						
		@Bulkhead(name="bulkheadservice1",fallbackMethod="fallbackHeadBack")

                https://www.vinsguru.com/bulkhead-pattern-microservice-design-patterns/
				
		
		b. FixedThreadPool - Queue with fixed thread pool
  
  