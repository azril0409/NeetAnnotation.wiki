## @NActivity
You can enhance your Activity with the `@NActivity` annotation<br/>
Its value parameter must be a valid layout id, that will be used as the Content View for the activity.

**Usage example:**
```java
@NActivity (R.layout.main)
public class MyActivity extends Activity {

    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        AnnotationHelp.onCreate(this, savedInstanceState);
    }

    @Override
    public void onSaveInstanceState(Bundle outState) {
        super.onSaveInstanceState(outState);
        AnnotationHelp.onSaveInstanceState(this, outState);
    }

    @Override
    protected void onActivityResult(int requestCode, int resultCode, Intent data) {
        super.onActivityResult(requestCode, resultCode, data);
        AnnotationHelp.onActivityResult(this, requestCode, resultCode, data);
    }

    @Override
    public boolean onCreateOptionsMenu(Menu menu) {
        return AnnotationHelp.onCreateOptionsMenu(this, getMenuInflater(), menu);
    }

    @Override
    public boolean onOptionsItemSelected(MenuItem item) {
        final boolean b = super.onOptionsItemSelected(item);
        return b | AnnotationHelp.onOptionsItemSelected(this, item);
    }
}
```
or
```java
@NActivity (R.layout.main)
public class MyActivity extends AnnotationActivity{}
```
if compile **NeetAnnotationSupport.jar**
```java
@NActivity (R.layout.main)
public class MyActivity extends AnnotationCompatActivity{}
```
