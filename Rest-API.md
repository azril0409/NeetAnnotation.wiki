The REST API allows you to quickly write REST clients using clean interfaces.<br/>
<br/>
It is a wrapper around the great [Spring Android](http://projects.spring.io/spring-android/) RestTemplate Module. As such, if you want to use the REST API, you should make sure that your application has the right [Jars](http://repo.spring.io/release/org/springframework/android/spring-android-rest-template/) or [Gradle dependencies](https://mvnrepository.com/artifact/org.springframework.android/spring-android-rest-template) set.<br/>
<br/>
You should also read the Spring Android [RestTemplate Module Documentation](https://docs.spring.io/spring-android/docs/1.0.x/reference/htmlsingle/#rest-template), to know more about entity serialization / deserialization and how the RestTemplate works.<br/>
You must add the `NeetRestApi` plugin your project
## **Create your REST API interface**
The Rest API works with a `@RestApi` annotated interface. It's the entry point
### **Converters**
You MUST define converters field on this `@RestApi` annotation, which corresponds to the Spring `HttpMessageConverter`s that will be provided to the `RestTemplate`.
```java
@RestApi(converters = { GsonHttpMessageConverter.class })
public interface MyRestClient {
    @Get("http://www......")
    Response requestFind();
}
```
If multiple converters are defined, then Spring will run through them until it finds one able to handle the requests mime type. For example:
```java
@RestApi(converters = { GsonHttpMessageConverter.class, StringHttpMessageConverter.class })
public interface MyRestClient {
    @Get("http://www......")
    Response requestFind();
}
```
if you don't add any `HttpMessageConverter`, it default have `FormHttpMessageConverter`.



