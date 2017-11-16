## **@NService**
You can enhance your Service with the `@NService` annotation.<br/>
Its value parameter will return on `onStartCommand`.<br/>
<br/>
**Usage example:**
```java
@NService
public class MyService extends Service{

    @Override
    public void onCreate() {
        super.onCreate();
        BindService.onCreate(this);
    }
}
```
or
```java
@NService
public class MyService extends AnnotationService{
    @StartAction
    void onStartAction(){
    }
}