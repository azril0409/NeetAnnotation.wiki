## **@NFragment**

You can enhance your Fragment with the `@NFragment` annotation<br/>
Its value parameter must be a valid layout id, that will be used as the View for return the `onCreateView`.

**Usage example:**<br/>
This sample with resource layout my_activity.xml
```java
@NFragment(MyFragmentBinding.class)
public class MyFragment extends Fragment{

    @AfterInject
    fun onInjected() {
    }
}
```
or

```java
@NFragment(resName = "my_fragment")
public class MyFragment extends Fragment{

    @AfterInject
    fun onInjected() {
    }
}
```
or
```java
@NFragment
public class MyFragment extends Fragment{

    @AfterInject
    fun onInjected() {
    }
}
```

Create method.
```java
MyFragment_ArgumentBuilder().build()
```
***
[Home](/azril0409/NeetAnnotation/wiki)