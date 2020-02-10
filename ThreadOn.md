## **Defining the ThreadOn** 
First, Should create an interface annotated with `@ThreadOn`
That most important is you should implement same method in the enhanced class<br/>
```java
@NActivity
public class MainActivity extends AnnotationActivity {
    @ThreadOn(ThreadOn.Mode.Background)
    void doSomeThingInBackgroundThread(){}

    @ThreadOn(ThreadOn.Mode.UIThread)
    void doSomeThingInMainThread(){}
}
```