## @NView
You can enhance your View with the `@NView` annotation<br/>
Its value parameter must be a valid layout id to inflate `View`

**Usage example:**<br/>
This sample with resource layout my_view.xml
```java
@NView(MyViewBinding.class)
public class MyView extends LinearLayout { 
    @AfterInject
    public void onInjected() {
    }
}
```
or
```java
@NView(resName = "my_view")
public class MyView extends LinearLayout { 
    @AfterInject
    public void onInjected() {
    }
}
```
or
```java
@NView
public class MyView extends LinearLayout { 
    @AfterInject
    public void onInjected() {
    }
}
```
***
[Home](/azril0409/NeetAnnotation/wiki)