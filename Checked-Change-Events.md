## **@CheckedChange**
The `@CheckedChange` annotation is intended to be used on methods to receive events defined by `android.widget.CompoundButton.OnCheckedChangeListener.onCheckedChanged(CompoundButton, boolean)` when the check state of a compound button has changed.<br/>
All methods may have one or two parameters.<br/>
The view id can be set in the annotation parameter, ie `@CheckedChange(R.id.myCheckBox)`.<br/>
If the same method handles multiple views, multiple view ids can be given in the following format: `@CheckedChange({R.id.myCheckBox, R.id.myOtherCheckBox})`.<br/>
If the view id is not set, the name of the method will be used to guess the view id.<br/>
<br/>
**Usage example:**
```java
@NActivity
public class MyActivity extends AnnotationActivity{
    // listen R.id.myCheckBox1 checked change event
    @CheckedChange
    void myCheckBox1CheckedChanged(boolean isChecked){
        //TODO something when myCheckBox1 checked change event
    }

    // listen R.id.myCheckBox2 checked change event
    @CheckedChange
    void myCheckBox2(boolean isChecked){
        //TODO something when myCheckBox2 checked change event
    }

    @CheckedChange(R.id.myCheckBox3)
    void onCheckedChanged(CompoundButton myCheckBox,boolean isChecked){
        //TODO something when myCheckBox3 checked change event
    }

    @CheckedChange({R.id.myCheckBox4,R.id.myCheckBox5})
    void twoCheckBoxCheckedChanged(boolean isChecked, CompoundButton myCheckBox){
        //TODO something when myCheckBox4 or myCheckBox5 checked change event
    }
}
```
## **@FocusChange**
The `@FocusChange` annotation is intended to be used on methods to receive events defined by `android.view.View.OnFocusChangeListener(View, boolean)` when the check state of a compound button has changed.<br/>
All methods may have zero to two parameters.<br/>
The view id can be set in the annotation parameter, ie `@FocusChange(R.id.myView)`.<br/>
If the same method handles multiple views, multiple view ids can be given in the following format: `@FocusChange({R.id.myView, R.id.myOtherView})`.<br/>
If the view id is not set, the name of the method will be used to guess the view id.<br/>
<br/>
**Usage example:**
```java
@NActivity
public class MyActivity extends AnnotationActivity{
    // listen R.id.myView1 focus change event
    @FocusChange
    void myView1FocusChanged(){
        //TODO something when myView1 focus change event
    }

    // listen R.id.myView2 focus change event
    @FocusChange
    void myView2(boolean hasFocus){
        //TODO something when myView2 focus change event
    }

    // listen R.id.myView3 focus change event
    @FocusChange
    void myView3(View view){
        //TODO something when myView3 focus change event
    }

    @FocusChange(R.id.myView4)
    void onFocusChanged(View view,boolean hasFocus){
        //TODO something when myView4 focus change event
    }

    @FocusChange({R.id.myView5,R.id.myView6})
    void twoViewFocusChanged(boolean hasFocus, View view){
        //TODO something when myView5 or myView6 focus change event
    }
}
```