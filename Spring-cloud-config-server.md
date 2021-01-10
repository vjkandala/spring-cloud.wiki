https://www.youtube.com/watch?v=kq8rVPnWiBY

Why do we need config server ? (https://www.youtube.com/watch?v=8a7Ni00SAXw&list=PLq3uEqRnr_2FQzG0XhFMGx9Uyyk8y-Q85&index=2&ab_channel=GreenLearner)

* configuration in distributed system ? 
* If any change in properties need to be restarted

What is config server ? 

* changing configuration at runtime
* No need to restart
* Externalizing the configuration
* Ideal for cloud native application

Spring cloud config server ? 

* It provides client and server support for externalizing configuration in the distributed system.
* Configuration files will be in github

Steps to Enables :
* @EnableConfigServer 

* application.properties : 

* server:

  port: 8090

* spring:

  cloud:

    config:

      server:

        git:

          uri: https://github.com/greenlearner01/cloud-config-props
    name : "Application-name"

    profile: prod

* @Value("${value : no value}") // No value is picked if value is not present in the configuration file

* @Configuration // other way to access config names

* * @ConfigrationProperties(prefix="value") //start with value in the application file

* With out restarting how to see the config chnages ? 
* * @RefreshScope and call localhost:8080/refresh end point

 

