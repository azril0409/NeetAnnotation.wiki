## @NView
You can enhance your View with the `@NView` annotation<br/>
Its value parameter must be a valid layout id to inflate `View`

**Usage example:**
```java
@View(R.layout.my_view)
public class MyView extends LinearLayout {

    public MyView() {
        AnnotationHelp.init(this);
    }
}
```