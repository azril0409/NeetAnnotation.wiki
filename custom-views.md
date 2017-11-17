## @NViewGroup
You can enhance your ViewGroup with the `@NViewGroup` annotation<br/>
Its value parameter must be a valid layout id to inflate `ViewGroup`

**Usage example:**
```java
@ViewGroup (R.layout.my_view)
public class MyView extends LinearLayout {

    public MyView() {
        AnnotationHelp.init(this);
    }
}
```