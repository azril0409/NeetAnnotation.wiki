## **Defining the SharedPreferences**
First, Should create an interface annotated with @SharedPref to define the SharedPreferences.<br/>
The resource id or String can be set in the annotation parameter.<br/>
If the not set any parameter, the name of the field will be used.<br/>
```
@SharedPref
public interface MyPrefs {
    @PrefKey("name")
    @DefaultString("Trump")
    String name();

    @PrefKey("name")
    void setName(String name);

    @PrefKey(keyRes = R.string.pref_age)
    int age();

    @PrefKey(keyRes = R.string.pref_age)
    void setAge(int age);

    @PrefKey
    boolean isPresident();

    @PrefKey
    void isPresident(boolean isPresident);
}
```
Then, you can get an instance of the generated helper in any enhanced class with the @Pref annotation.
```
@NActivity
public class MyActivity extends AnnotationActivity{
  @Pref
  MyPrefs myPrefs;
}
```
or get an instance by SharedPrefHelp
```
public class MyActivity extends Activity{
    MyPrefs myPrefs = SharedPrefHelp.newInstance(this,MyPrefs.class);
}
```