## **@NFragment**

You can enhance your Fragment with the `@NFragment` annotation<br/>
Its value parameter must be a valid layout id, that will be used as the View for return the `onCreateView`.

**Usage example:**
```java
@NFragment(FragmentMyBinding.class)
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
This sample pair layout with my_fragment.xml


Create method.
```java
MyFragment_ArgumentBuilder().build()
```
***
[Home](/azril0409/NeetAnnotation/wiki)