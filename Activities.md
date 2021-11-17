## @NActivity
You can enhance your Activity with the `@NActivity` annotation<br/>
The value parameter support [ViewBinding](https://developer.android.com/topic/libraries/view-binding) class, that will be used as the Content View for the activity.
Also you can not input any parameter, Neet Annotation can automatically pair resource by name format.

**Usage example:**<br/>
This sample with resource layout my_activity.xml
```java
@NActivity(MyActivityBinding.class)
public class MyActivity extends AppCompatActivity {

    @AfterInject
    public void onInjected() {
    }
}
```
or
```java
@NActivity(resName = "my_activity")
public class MyActivity extends AppCompatActivity{

    @AfterInject
    public void onInjected() {
    }
}
```
or
```java
@NActivity
public class MyActivity extends AppCompatActivity{

    @AfterInject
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
***
[Home](/azril0409/NeetAnnotation/wiki)