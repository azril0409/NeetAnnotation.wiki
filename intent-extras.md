## **@Extra**
The `@Extra` annotation indicates that an activity field should be injected with the corresponding [Extra](https://developer.android.com/reference/android/os/Bundle.html) from the Intent that was used to start the activity.<br/>
In the Fragment. Is should be injected with the corresponding Extra from Argument.<br/>
<br/>
**Usage example:**
```java
@NActivity
public class MyActivity extends Activity{
    @Extra("text1")
    String text;

    // The text2 of the extra will be "text2"
    @Extra
    String text2;
}
```
## **@SaveInstance**
The attributes values are automatically saved when the system call onSaveInstanceState(Bundle).<br/>
All of those values are restored when onCreate(Bundle) is called by the system.<br/>
<br/>
**Usage example:**
```java
@NActivity
public class MyActivity extends Activity{
    @SaveInstance("text1")
    String text;

    @SaveInstance
    String text2;
}
```
**Usage example:**
```java
@NActivity
public class Activity1 extends Activity{
    @Click
    void startActivity2(){
        Activity2_.IntentBuilder().name("Donald").surname("Trump").startActivity();
    }
}

@NActivity
public class Activity2 extends Activity{
    @Extra
    String name; //it will be "Donald"
    @Extra
    String surname; //it will be "Trump"
}
```
Also can call bundle() to get Intent or Fragment.<br/>
<br/>
**Usage example:**
```java
void startActivity(){
    Intent intent = Activity2_.IntentBuilder().name("Donald").surname("Trump").bundle();
    context.startActivity(intent);
}

void addFragment(){
    Fragment myFragment = MyFragment_.ArgumentBuilder().name("Donald").surname("Trump").bundle();
    FragmentManager fragmentManager = getFragmentManager();
    FragmentTransaction fragmentTransaction = fragmentManager.beginTransaction();
    fragmentTransaction.add(R.id.frameLayout, myFragment);
    fragmentTransaction.commit();
}
```
***
[Home](/azril0409/NeetAnnotation/wiki)