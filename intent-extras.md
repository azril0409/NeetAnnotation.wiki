## **@Extra**
The `@Extra` annotation indicates that an activity field should be injected with the corresponding [Extra](https://developer.android.com/reference/android/os/Bundle.html) from the Intent that was used to start the activity.<br/>
In the Fragment. Is should be injected with the corresponding Extra from Argument.<br/>
<br/>
**Usage example:**
```java
@NActivity
public class MyActivity extends AnnotationActivity{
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
public class MyActivity extends AnnotationActivity{
    @SaveInstance("text1")
    String text;

    @SaveInstance
    String text2;
}
```
## **IntentBuilder**
IntentBuilder can auto build a field, if it have same Extra setting.<br/>
First, you should create the class to extends IntentBuilder.<br/>
Second, setting Extra in the class.<br/>
Than, give parameter when it new a instance.<br/>
<br/>
**Usage example:**
```java
public class MyIntentBuilder extends IntentBuilder{
    @Extra
    String name;
    @Extra
    String surname;
    public MyIntentBuilder (String name, String surname){
        this.name = name;
        this.surname = surname;
    }
}

@NActivity
public class Activity1 extends AnnotationActivity{
    @Click
    void startActivity2(){
        new MyIntentBuilder("Donald","Trump").startActivity(this,Activity2.class);
    }
}

@NActivity
public class Activity2 extends AnnotationActivity{
    @Extra
    String name; //it will be "Donald"
    @Extra
    String surname; //it will be "Trump"
}
```
Also can call bundle() to get Bundle.<br/>
<br/>
**Usage example:**
```java
void startActivity(){
    Bundle bundle = new MyIntentBuilder("Donald","Trump").bundle();
    Intent intent = new Intent(context,Activity2.class);
    intent.putExtras(bundle);
    context.startActivity(intent);
}

void addFragment(){
    Bundle bundle = new MyIntentBuilder("Donald","Trump").bundle();
    Fragment myFragment = new MyFragment();
    myFragment.setArguments(bundle);
    FragmentManager fragmentManager = getFragmentManager();
    FragmentTransaction fragmentTransaction = fragmentManager.beginTransaction();
    fragmentTransaction.add(R.id.frameLayout, myFragment);
    fragmentTransaction.commit();
}

```