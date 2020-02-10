## **@NFragment**

You can enhance your Fragment with the `@NFragment` annotation<br/>
Its value parameter must be a valid layout id, that will be used as the View for return the `onCreateView`.

**Usage example:**
```java
@NFragment(R.layout.main)
public class MyFragment extends Fragment{

    @AfterAnnotation
    fun onInjected() {
    }
}
```
Create method.
```java
MyFragment_ArgumentBuilder().build()
```