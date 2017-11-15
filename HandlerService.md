## **Defining the ThreadHandler** 
First, Should create an interface annotated with `@ThreadHandler`
```java
@ThreadHandler
interface MainHander{

    void doSomeThingInBackground();

    void showResultInUIThread();
}
```
Then, you can get an instance of the generated helper in any enhanced class with the `@HandlerService` annotation.<br/>
That most important is you should implement same method in the enhanced class<br/>
```java
@NActivity
public class MainActivity extends AnnotationActivity {
    @HandlerService
    MainHander mainHander;

    void doSomeThingInBackground(){}

    void showResultInUIThread(){}
}
```
```java
@NActivity
public class MainActivity extends AnnotationActivity implements MainHander{
    @HandlerService
    MainHander mainHander;

    @Override
    void doSomeThingInBackground(){}

    @Override 
    void showResultInUIThread(){}
}
```
## **@Background**
Second, add `@Background` annotation on the method.<br/>
Then, you can call method from handlerservice.<br/>
It will call implementation method in background thread.<br/>
If you not add an annotation on the method, it will follow this thread.<br/>

```java
@NActivity
public class MainActivity extends AnnotationActivity{
    @HandlerService
    MainHander mainHander;

    @Click()
    void onClick(){
        mainHander.doSomeThingInBackground();
    }

    @Background
    void doSomeThingInBackground(){
        //TODO something in background thread
        mainHander.showResultInUIThread();
    }

    void showResultInUIThread(){
        //TODO something follow background thread
    }
}
```
## **@UiThread**
The `@UiThread` annotation on the method.<br/>
You can call method from handlerservice.<br/>
It will call implementation method in main thread.<br/>

```java
@NActivity
public class MainActivity extends AnnotationActivity{
    @HandlerService
    MainHander mainHander;

    @Click()
    void onClick(){
        mainHander.doSomeThingInBackground();
    }

    @Background
    void doSomeThingInBackground(){
        //TODO something in background thread
        mainHander.showResultInUIThread();
    }

    @UiThread
    void showResultInUIThread(){
        //TODO something in main thread
    }
}
```