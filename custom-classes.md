## @NBean
You can enhance your class with the `@NBean` annotation.<br/>
<br/>
**Usage example:**
```java
@NBean
public class MyClass{

}
```
## **Injecting enhanced classes**
```java
@NBean
public class MyClass{

}

@NActivity
public class MyActivity extends AnnotationActivity{
    @Bean
    MyClass myClass;
}
```
Also can omit `@NBean`.
For the case, it will be `@NBean(NBean.Scope.Default)`.
```java
public class MyClass{

}

@NActivity
public class MyActivity extends AnnotationActivity{
    @Bean
    MyClass myClass;
}
```
## **newInstance**
```java
public class MyActivity extends Activity{
    MyClass myClass = BeanHelp.newInstance(this,MyClass.class);
}
```
## **Injecting implementations in assignable**
```java
public interface MyInterface{
}

@NBean
public class MyImplementation implements MyInterface{

}

@NActivity
public class MyActivity extends AnnotationActivity{
    @Bean(MyImplementation.class)
    MyInterface myInterface;
}
```
### **Executing code after dependency injection**
```java
@Bean
public class MyClass  {

    @AfterAnnotation
    void onAfterAnnotation(){
    }
}
```
###  **Scopes**
* the default scope: a new bean instance is created each time a bean must be injected.
* the singleton scope: a new instance of the bean is created the first time it is needed. It is then retained and the same instance is always injected.
```java
@NBean(NBean.Scope.Singleton)
public class MyClass  {

}
```
### Usage example:
```java
@NBean
public class MyProgressDialog  {
    @RootContext
    Context context;
    @ThreadHandler
    interface MyThreadHandler{
        @NotProguard
        void showProgressDialog();
    }
    @HandlerService
    MyThreadHandler myThreadHandler;
    String title,message;

    public void show(String title, String message){
        this.title = title;
        this.message= message;
        myThreadHandler.showProgressDialog();
    }
    
    @UIThread
    void showProgressDialog(){
        ProgressDialog.show(context, title,message);
    }
}
```