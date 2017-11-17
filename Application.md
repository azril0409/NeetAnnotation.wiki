## @NApplication 
You can enhance your Application with the `@NApplication` annotation<br/>
<br/>
**Usage example:**
```java
@NApplication 
public class MyApplication extends Application {
    public void onCreate() {
        super.onCreate()
        AnnotationHelp.onCreate(this)
    }
}
```