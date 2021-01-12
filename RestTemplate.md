RestTemplate : https://www.youtube.com/watch?v=5WXk88r9T90&list=PLq3uEqRnr_2Hb9M-hz6GPVg_x9TUQ9PJA&index=17&ab_channel=GreenLearner

* Different Methods are available 
* * exchange()
* * (http_method)ForEntity() - ex: getForEntity(),postForEntity()
* * (http_method)ForObject() - ex : getForObject(), PostForObject()
* * RestTemplate template = new RestTemplate();

* Another way to create restTemplate is RestTemplateBuilder
* * @Configuration
* * public RestTemplate restTemplate(RestTemplateBuilder builder){builder.build();}