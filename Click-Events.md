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
    void button2 (){
        //TODO something when button2 clicked
    }

    @Click(R.id.button3)
    void onClicked(){
        //TODO something when button3 clicked
    }

    @Click({R.id.button4,R.id.button5})
    void wwoButtonsClicked(){
        //TODO something when button4 or button5 clicked
    }
}
```
parameter type can be View or nothing
```java
@Click
void button1Clicked(){
   //TODO something when button1 clicked
}

@Click
void button1Clicked(View view){
    //TODO something when button1 clicked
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
    void button1LongClicked(){
        //TODO something when button1 long clicked
    }

    // listen R.id.button2long click event 
    @LongClick
    void button2(){
        //TODO something when button2 long clicked
    }

    @LongClick(R.id.button3)
    void onLongClicked(){
        //TODO something when button3 long clicked
    }

    @LongClick({R.id.button4,R.id.button5})
    void wwoButtonsLongClicked(){
        //TODO something when button4 or button5 long clicked
    }
}
```
parameter type can be View or nothing
```java
@LongClick
void button1LongClick(){
   //TODO something when button1 long clicked
}

@LongClick
void button1LongClick(View view){
    //TODO something when button1 long  clicked
}
```