## **Defining the SharedPreferences**
First, Should create an interface annotated with `@SharedPref` to define the SharedPreferences.<br/>

```java
@SharedPref
public interface MyPrefs {
    @PrefKey("name")
    @DefaultString("Trump")
    String getName();

    @PrefKey("name")
    void setName(String name);

    @PrefKey(keyRes = R.string.pref_age)
    int getAge();

    @PrefKey(keyRes = R.string.pref_age)
    void setAge(int age);

    @PrefKey
    boolean isPresident();

    @PrefKey
    void isPresident(boolean isPresident);
}
```
Then, you can get an instance of the generated helper in any enhanced class with the `@Pref` annotation.
```java
@NActivity
public class MyActivity extends AnnotationActivity{
  @Pref
  MyPrefs myPrefs;
}
```
or get an instance by `SharedPrefHelp`
```java
public class MyActivity extends Activity{
    MyPrefs myPrefs = SharedPrefHelp.newInstance(this,MyPrefs.class);
}
```
## **Set value**
The methed return Void and one parameter.<br/>
The resource id or String can be set in the annotation parameter.<br/>
If the not set any parameter, the name of the field will be used.<br/>
It is the same as calling the `edit().putXXX().apply()` method.
```java
@SharedPref
public interface MyPrefs {
    @PrefKey("name")
    void setName(String name);

    @PrefKey(keyRes = R.string.pref_age)
    void setAge(int age);

    @PrefKey
    void isPresident(boolean isPresident);
}
```
## **Get Value**
The methed return nat Void and no parameter.<br/>
The resource id or String can be set in the annotation parameter.<br/>
If the not set any parameter, the name of the field will be used.<br/>
It is the same as calling the `getXXX()` method.
```java
@SharedPref
public interface MyPrefs {
    @PrefKey("name")
    @DefaultString("Trump")
    String getName();

    @PrefKey(keyRes = R.string.pref_age)
    int getAge();

    @PrefKey
    boolean isPresident();
}
```