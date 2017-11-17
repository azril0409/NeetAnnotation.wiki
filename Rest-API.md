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
    Response request();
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
    Response request();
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
    Response request();
}
```
# **REST API methods**
## **@Path**
You can annotate your method parameters with the `@Path` annotation, to explicitly mark them as path variables. You must add the corresponding placeholder in the URL. 
You must  set a URL variable name than the method parameter name, by using the `@Path` annotation parameter.

```java
@RestApi(rootUrl = "https://maps.googleapis.com/maps/api", converters = {GsonHttpMessageConverter.class})
public interface MyRestClient {
    @Get("/elevation/json?locations={latitude},{longitude}")
    Response request(@Path("latitude") float latitude, @Path("longitude") float longitude);
}
```
## **@Body**
This annotation can be used to add a http message body parameter to the request from a method parameter. This annotation only can be used with a method which be annotated with `@Post`, `@Put`, `@Delete` or `@Patch`. Only one `@Body` parameter is acceptable in the method.

```java
@RestApi(rootUrl = "https://maps.googleapis.com/maps/api", converters = {GsonHttpMessageConverter.class})
public interface MyRestClient {
    @Get("/elevation/json?locations={latitude},{longitude}")
    Response request(@Path("latitude") float latitude, @Path("longitude") float longitude, @Body String content);
}
```
## **@Field**
This annotation can be used to add a form-encoded parameter to the request from a method parameter. The annotation value should be the name of the form-encoded parameter, if not specified, the method parameter name will be used as the name of the form-encoded parameter. 
```java
@RestApi(rootUrl = "https://maps.googleapis.com/maps/api", converters = {GsonHttpMessageConverter.class})
public interface MyRestClient {
    @Get("/elevation/json")
    Response request(@Field("locations") String locations);
}
```
## **Call**
You can also return a `Call` parameterized by the expected result type, which gives you access to to the response context. For instance, it could be useful to check the HTTP headers of the response.<br/>
Call may be executed synchronously with `execute()`, or asynchronously with `enqueue(library.nettoffice.com.restapi.ResponseCallBack<T>)`.
```java
@RestApi(rootUrl = "https://maps.googleapis.com/maps/api", converters = {GsonHttpMessageConverter.class})
public interface MyRestClient {
    @Get("/elevation/json?locations={latitude},{longitude}")
    Call<Response> request(@Path("latitude") float latitude, @Path("longitude") float longitude);
}
```
## **@Get**
Send a request with GET HTTP Method.<br/>
Your method can return nothing,<br/>
```java
@RestApi(rootUrl = "https://maps.googleapis.com/maps/api", converters = {GsonHttpMessageConverter.class})
public interface MyRestClient {
    @Get("/elevation/json?locations={latitude},{longitude}")
    void request(@Path("latitude") float latitude, @Path("longitude") float longitude);
}
```
or a class representing the object contained in the HTTP response.
```java
@RestApi(rootUrl = "https://maps.googleapis.com/maps/api", converters = {GsonHttpMessageConverter.class})
public interface MyRestClient {
    @Get("/elevation/json?locations={latitude},{longitude}")
    Response requestRetrunResponse(@Path("latitude") float latitude, @Path("longitude") float longitude);

    @Get("/elevation/json?locations={latitude},{longitude}")
    Call<Response> requestRetrunCall(@Path("latitude") float latitude, @Path("longitude") float longitude);

    @Get("/elevation/json?locations={latitude},{longitude}")
    ResponseEntity<Response> requestRetrunResponseEntity(@Path("latitude") float latitude, @Path("longitude") float longitude);
}
```
## **@Post**
Send a request with POST HTTP method.<br/>
The POST HTTP method is used to add objects to a REST resource. You only need to add a parameter representing the object to your annotated method. The allowed return types are the same as `@Get`.<br/>
```java
@RestApi(rootUrl = "https://maps.googleapis.com/maps/api", converters = {GsonHttpMessageConverter.class})
public interface MyRestClient {
    @Post("/elevation/json?locations={latitude},{longitude}")
    void request(@Path("latitude") float latitude, @Path("longitude") float longitude);

    @Post("/elevation/json?locations={latitude},{longitude}")
    Response requestRetrunResponse(@Path("latitude") float latitude, @Path("longitude") float longitude);

    @Post("/elevation/json?locations={latitude},{longitude}")
    Call<Response> requestRetrunCall(@Path("latitude") float latitude, @Path("longitude") float longitude);

    @Post("/elevation/json?locations={latitude},{longitude}")
    ResponseEntity<Response> requestRetrunResponseEntity(@Path("latitude") float latitude, @Path("longitude") float longitude);
}
```
## **@Put**
Send a PUT HTTP Method request. The allowed are the same as `@Get`.
```java
@RestApi(rootUrl = "https://maps.googleapis.com/maps/api", converters = {GsonHttpMessageConverter.class})
public interface MyRestClient {
    @Put("/elevation/json?locations={latitude},{longitude}")
    void request(@Path("latitude") float latitude, @Path("longitude") float longitude);

    @Put("/elevation/json?locations={latitude},{longitude}")
    Response requestRetrunResponse(@Path("latitude") float latitude, @Path("longitude") float longitude);

    @Put("/elevation/json?locations={latitude},{longitude}")
    Call<Response> requestRetrunCall(@Path("latitude") float latitude, @Path("longitude") float longitude);

    @Put("/elevation/json?locations={latitude},{longitude}")
    ResponseEntity<Response> requestRetrunResponseEntity(@Path("latitude") float latitude, @Path("longitude") float longitude);
}
```
## **@Delete**
Send a DELETE HTTP Method request. The allowed return types are the same as `@Get`.
```java
@RestApi(rootUrl = "https://maps.googleapis.com/maps/api", converters = {GsonHttpMessageConverter.class})
public interface MyRestClient {
    @Delete("/elevation/json?locations={latitude},{longitude}")
    void request(@Path("latitude") float latitude, @Path("longitude") float longitude);

    @Delete("/elevation/json?locations={latitude},{longitude}")
    Response requestRetrunResponse(@Path("latitude") float latitude, @Path("longitude") float longitude);

    @Delete("/elevation/json?locations={latitude},{longitude}")
    Call<Response> requestRetrunCall(@Path("latitude") float latitude, @Path("longitude") float longitude);

    @Delete("/elevation/json?locations={latitude},{longitude}")
    ResponseEntity<Response> requestRetrunResponseEntity(@Path("latitude") float latitude, @Path("longitude") float longitude);
}
```
## **@Patch**
Send a Patch HTTP Method request. The allowed return types are the same as `@Get`.
```java
@RestApi(rootUrl = "https://maps.googleapis.com/maps/api", converters = {GsonHttpMessageConverter.class})
public interface MyRestClient {
    @Patch("/elevation/json?locations={latitude},{longitude}")
    void request(@Path("latitude") float latitude, @Path("longitude") float longitude);

    @Patch("/elevation/json?locations={latitude},{longitude}")
    Response requestRetrunResponse(@Path("latitude") float latitude, @Path("longitude") float longitude);

    @Patch("/elevation/json?locations={latitude},{longitude}")
    Call<Response> requestRetrunCall(@Path("latitude") float latitude, @Path("longitude") float longitude);

    @Patch("/elevation/json?locations={latitude},{longitude}")
    ResponseEntity<Response> requestRetrunResponseEntity(@Path("latitude") float latitude, @Path("longitude") float longitude);
}
```
# **Configure your REST API methods**
## **ContentType**
The ContentType entity header is used to indicate the media type of the resource.
If you not set it, it will be `content-type:application/x-www-form-urlencoded; charset=utf-8`
```java
@RestApi(rootUrl = "https://maps.googleapis.com/maps/api", converters = {GsonHttpMessageConverter.class})
public interface MyRestClient {
    @Get("/elevation/json?locations={latitude},{longitude}")
    @ContentType(MediaType.APPLICATION_JSON)
    Response request(@Path("latitude") float latitude, @Path("longitude") float longitude);
}
```
## **@Accept**
You can negotiate the response format expected by your REST client.
```java
@RestApi(rootUrl = "https://maps.googleapis.com/maps/api", converters = {GsonHttpMessageConverter.class})
public interface MyRestClient {
    @Get("/elevation/json?locations={latitude},{longitude}")
    @Accept(contentType = MediaType.APPLICATION_JSON)
    Response requestFromJson(@Path("latitude") float latitude, @Path("longitude") float longitude);

    @Get("/elevation/xml?locations={latitude},{longitude}")
    @Accept(contentType = MediaType.APPLICATION_XML)
    Response requestFromXml(@Path("latitude") float latitude, @Path("longitude") float longitude);
}
```
## **@Header/Headers**
You can add static headers to your requests by annotating them with the `@Headers`.<br/>
If you just want to add one header, you can use `@Header` instead.<br/>
If you want to add header at run time, you can use `@Header` in method parameters.<br/>
```java
@RestApi(rootUrl = "https://maps.googleapis.com/maps/api", converters = {GsonHttpMessageConverter.class})
public interface MyRestClient {
    @Get("/elevation/json?locations={latitude},{longitude}")
    @Header(name = "token", value = "tGzv3JOkF0XG5Qx2TlKWIA")
    Response request(@Path("latitude") float latitude, @Path("longitude") float longitude);

    @Get("/elevation/json?locations={latitude},{longitude}")
    @Headers({
        @Header(name = "token", value = "tGzv3JOkF0XG5Qx2TlKWIA"),
        @Header(name = "Cache-Control", value = "no-cache")})
    Response request(@Path("latitude") float latitude, @Path("longitude") float longitude);

    @Get("/elevation/json?locations={latitude},{longitude}")
    Response request(@Path("latitude") float latitude, @Path("longitude") float longitude,@Header(name = "token") String token);
}
```
## **@Cookie**
The Cookie HTTP request header contains stored HTTP cookies previously sent by the server with the Set-Cookie header.
```java
@RestApi(rootUrl = "https://maps.googleapis.com/maps/api", converters = {GsonHttpMessageConverter.class})
public interface MyRestClient {
    @Get("/elevation/json?locations={latitude},{longitude}")
    Response request(@Path("latitude") float latitude, @Path("longitude") float longitude,@Cookie("token") String token);
}
```
## **@Authorization**
In the context of an HTTP transaction, basic access authentication is a method for an HTTP user agent to provide a user name and password when making a request.<br/>
The `@Authorization` annotation parameter will only can be instance of `org.springframework.http.HttpAuthentication` type
```java
@RestApi(rootUrl = "https://maps.googleapis.com/maps/api", converters = {GsonHttpMessageConverter.class})
public interface MyRestClient {
    @Get("/elevation/json?locations={latitude},{longitude}")
    Response request(@Path("latitude") float latitude, @Path("longitude") float longitude,@Authorization HttpBasicAuthentication authentication);
}
```
# **Customize REST API interface**