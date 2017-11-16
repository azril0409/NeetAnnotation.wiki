## **@NService**
You can enhance your Service with the @NService annotation.<br/>
Its value parameter will return on onStartCommand with extends AnnotationService.<br/>
<br/>
**Usage example:**
```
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
```
@NService
public class MyService extends AnnotationService{
    @StartAction
    void onStartAction(){
    }
}