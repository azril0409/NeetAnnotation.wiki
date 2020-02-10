## @NActivity
You can enhance your Activity with the `@NActivity` annotation<br/>
Its value parameter must be a valid layout id, that will be used as the Content View for the activity.

**Usage example:**
```java
@NActivity(R.layout.main)
public class MyActivity extends Activity {

    @AfterAnnotation
    public void onInjected() {
    }
}
```
or
```java
@NActivity(R.layout.main)
public class MyActivity extends AppCompatActivity{

    @AfterAnnotation
    public void onInjected() {
    }
}
```
In manifest.xml 
```xml
<manifest>
    <application>
        <activity android:name="con.example.MyActivity_" />
    </application>
</manifest>
```
Start service method use
```java
MyActivity_.IntentBuilder(content).startActivity()
```