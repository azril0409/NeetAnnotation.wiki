The `@Touch` `@TouchDown` `@TouchMove` `@TouchUp` annotation indicates that a method must be called when the corresponding view touch event.<br/>
All methods may have zero to two parameters.<br/>
The view id can be set in the annotation parameter, ie `@Touch(R.id.myView)`.<br/>
If the same method handles multiple views, multiple view ids can be given in the following format: `@ItemClick({R.id.myView, R.id.myView})`.<br/>
If the view id is not set, the name of the method will be used to guess the view id.<br/>
<br/>
**Usage example:**
```java
@NActivity
public class MyActivity extends AnnotationActivity{
    // listen R.id.myView1 touch event
    @Touch
    void myView1Touched(){
        //TODO something when myView1 touch event
    }

    // listen R.id.myView2 touch event
    @ItemClick
    void myView2(){
        //TODO something when myView2 touch event
    }

    @ItemClick(R.id.myView3)
    void onTouched(){
        //TODO something when myView3 touch event
    }

    @ItemClick({R.id.myView4,R.id.myView5})
    void twoViewsTouched(){
        //TODO something when myView4 or myView5 touch event
    }
}
```
parameter type can be int for View or MotionEvent
```java
@Touch
void myView1Touched(){
    //TODO something when myView1 touch event
}

@Touch
void myView1Touched(View view){
    //TODO something when myView1 touch event
}

@Touch
void myView1Touched(MotionEvent motionEvent){
    //TODO something when myView1 touch event
}

@Touch
void myView1Touched(View view, MotionEvent motionEvent){
    //TODO something when myView1 touch event
}

@Touch
void myView1Touched(MotionEvent motionEvent, View view){
    //TODO something when myView1 touch event
}
```