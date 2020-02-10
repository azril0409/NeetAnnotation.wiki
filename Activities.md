## @NActivity
You can enhance your Activity with the `@NActivity` annotation<br/>
Its value parameter must be a valid layout id, that will be used as the Content View for the activity.

**Usage example:**
```java
@NActivity(R.layout.main)
public class MyActivity extends Activity {

}
```
or
```java
@NActivity(R.layout.main)
public class MyActivity extends AppCompatActivity{}
```