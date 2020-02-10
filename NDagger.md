## **@NDagger**
The `@NDagger` annotation indicates by [Dagger2](https://github.com/google/dagger).<br/>
First create the module.
```java
@Module
public class MyModule{
    @Provides
    public MyClass myClass(){
        return new MyClass()
    }
}
```
Then add the NDagger
```java
@NActivity
@NDagger(modules = MyModule.class)
public class MyActivity extends AnnotationActivity{
    @Inject
    MyModule myModule;
}
```
There have default modules `ContextModule` and `SystemModule`.<br/>
`Contextodule` can inject `Context` and `Application` etc.<br/>
`SystemModule` can inject same as calling the **Context.getSystemService()** method.<br/>