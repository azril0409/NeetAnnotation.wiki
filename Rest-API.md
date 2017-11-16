The REST API allows you to quickly write REST clients using clean interfaces.<br/>
<br/>
It is a wrapper around the great [Spring Android](http://projects.spring.io/spring-android/) RestTemplate Module. As such, if you want to use the REST API, you should make sure that your application has the right [Jars](http://repo.spring.io/release/org/springframework/android/spring-android-rest-template/) or [Gradle dependencies](https://mvnrepository.com/artifact/org.springframework.android/spring-android-rest-template) set.<br/>
<br/>
You should also read the Spring Android [RestTemplate Module Documentation](https://docs.spring.io/spring-android/docs/1.0.x/reference/htmlsingle/#rest-template), to know more about entity serialization / deserialization and how the RestTemplate works.<br/>
You must add the `NeetRestApi` plugin your project
## **Create your REST API interface**
The Rest API works with a `@RestApi` annotated interface. It's the entry point
### **Converters**
You must define converters field on this `@RestApi` annotation, which corresponds to the Spring `HttpMessageConverter`s that will be provided to the `RestTemplate`.<br/>
<br/>
**example for Google Maps Elevation API**
```java
@RestApi(converters = { GsonHttpMessageConverter.class })
public interface MyRestClient {
    @Get("https://maps.googleapis.com/maps/api/elevation/json?locations=39.7391536,-104.9847034")
    Response requestFind();
}
```
If multiple converters are defined, then Spring will run through them until it finds one able to handle the requests mime type. For example:
```java
@RestApi(converters = { GsonHttpMessageConverter.class, StringHttpMessageConverter.class })
```
if you don't add any `HttpMessageConverter`, it default have `FormHttpMessageConverter`.
### **Root url**
You will usually define a rootUrl in a @RestApi annotation,
```java
@RestApi(rootUrl = "https://maps.googleapis.com/maps/api", converters = {GsonHttpMessageConverter.class})
public interface MyRestClient {
    @Get("/elevation/json?locations=39.7391536,-104.9847034")
    Response requestFind();
}
```
### **Interceptors**
It may be useful to add an [interceptor](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/http/client/ClientHttpRequestInterceptor.html) to your Rest client. You can do that with the `interceptors` field in `@RestApi` annotation.

```java
class MyClientHttpRequestInterceptor implements ClientHttpRequestInterceptor{
    @Override
    public ClientHttpResponse intercept(HttpRequest request, byte[] data, ClientHttpRequestExecution execution) throws IOException {
        // do something
        return execution.execute(request, data);
    }
}

@RestApi(converters = {GsonHttpMessageConverter.class}, interceptors = { MyClientHttpRequestInterceptor.class })
public interface MyRestClient {
    @Get("https://maps.googleapis.com/maps/api/elevation/json?locations=39.7391536,-104.9847034")
    Response requestFind();
}
```
### **ResponseErrorHandler**
It may be useful to add an [ResponseErrorHandler](https://docs.spring.io/spring/docs/current/javadoc-api/org/springframework/web/client/ResponseErrorHandler.html) to your Rest client. You can do that with the `responseErrorHandler` field in `@RestApi` annotation.

```java
class MyResponseErrorHandler implements ResponseErrorHandler{
    @Override
    public boolean hasError(ClientHttpResponse response) throws IOException {
        return false;
    }

    @Override
    public void handleError(ClientHttpResponse response) throws IOException {
    }
}

@RestApi(converters = {GsonHttpMessageConverter.class}, responseErrorHandler = DefaultResponseErrorHandler.class)
public interface MyRestClient {
    @Get("https://maps.googleapis.com/maps/api/elevation/json?locations=39.7391536,-104.9847034")
    Response requestFind();
}
```
# **REST API methods**
## **@Path**
You can annotate your method parameters with the @Path annotation, to explicitly mark them as path variables. You must add the corresponding placeholder in the URL. 
You must  set a URL variable name than the method parameter name, by using the @Path annotation parameter.

```java
@RestApi(rootUrl = "https://maps.googleapis.com/maps/api", converters = {GsonHttpMessageConverter.class})
public interface MyRestClient {
    @Get("/elevation/json?locations={latitude},{longitude}")
    Response requestFind(@Path("latitude") float latitude, @Path("longitude") float longitude);
}
```
@Body
This annotation can be used to add a http message body parameter to the request from a method parameter. This annotation only can be used with a method which be annotated with @Post, @Put, @Delete or @Patch. Only one @Body parameter is acceptable in the method.

```java
@RestApi(rootUrl = "https://maps.googleapis.com/maps/api", converters = {GsonHttpMessageConverter.class})
public interface MyRestClient {
    @Get("/elevation/json?locations={latitude},{longitude}")
    Response requestFind(@Path("latitude") float latitude, @Path("longitude") float longitude, @Body String content);
}
```










Parameterized class