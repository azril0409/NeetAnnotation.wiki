## **@Click**
The `@Click` annotation indicates that a method must be called when the corresponding view is clicked.<br/>

The view id can be set in the annotation parameter, ie `@Click(R.id.myButton)`.<br/>
If the same method handles multiple views, multiple view ids can be given in the following format:
`@Click({R.id.myButton, R.id.myOtherButton})`.<br/>
If the view id is not set, the name of the method will be used to guess the view id.<br/>
<br/>
**Usage example:**
```java
@NActivity
public class MyActivity extends AnnotationActivity{
    // listen R.id.button1 click event
    @Click
    void button1Clicked(){
        //TODO something when button1 clicked
    }

    // listen R.id.button2 click event
    @Click
    void button2Clicked(View view){
        //TODO something when button2 clicked
    }

    // listen R.id.button3 click event 
    @Click
    void button3(){
        //TODO something when button3 clicked
    }

    // listen R.id.button4 click event 
    @Click
    void button4(View view){
        //TODO something when button4 clicked
    }

    @Click(R.id.button5)
    void onClicked(){
        //TODO something when button5 clicked
    }

    @Click(R.id.button6)
    void onClicked(View view){
        //TODO something when button6 clicked
    }

    @Click({R.id.button7,R.id.button8})
    void wwoButtonsClicked(){
        //TODO something when button7 or button8 clicked
    }

    @Click({R.id.button9,R.id.button10})
    void wwoButtonsClicked(View view){
        //TODO something when button9 or button10 clicked
    }
}
```
## **@LongClick**
The `@LongClick` annotation indicates that a method must be called when the corresponding view is long clicked.<br/>

The view id can be set in the annotation parameter, ie `@LongClick(R.id.myButton)`.<br/>
If the same method handles multiple views, multiple view ids can be given in the following format:
`@LongClick({R.id.myButton, R.id.myOtherButton})`.<br/>
If the view id is not set, the name of the method will be used to guess the view id.<br/>
<br/>
**Usage example:**
```java
@NActivity
public class MyActivity extends AnnotationActivity{
    // listen R.id.button1 long click event
    @LongClick
    void button1Clicked(){
        //TODO something when button1 long clicked
    }

    // listen R.id.button2 long click event
    @LongClick
    void button2Clicked(View view){
        //TODO something when button2 long clicked
    }

    // listen R.id.button3 long click event 
    @LongClick
    void button3(){
        //TODO something when button3 long clicked
    }

    // listen R.id.button4 long click event 
    @LongClick
    void button4(View view){
        //TODO something when button4 long clicked
    }

    @LongClick(R.id.button5)
    void onClicked(){
        //TODO something when button5 long clicked
    }

    @LongClick(R.id.button6)
    void onClicked(View view){
        //TODO something when button6 long clicked
    }

    @LongClick({R.id.button7,R.id.button8})
    void wwoButtonsClicked(){
        //TODO something when button7 or button8 long clicked
    }

    @LongClick({R.id.button9,R.id.button10})
    void wwoButtonsClicked(View view){
        //TODO something when button9 or button10 long clicked
    }
}
```