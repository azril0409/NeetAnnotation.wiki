The `@TextChange` annotation is intended to be used on methods to receive events defined by `android.text.TextWatcher.afterTextChanged(Editable)`.<br/>
All methods may have zero to three parameters.<br/>
The view id can be set in the annotation parameter, ie `@TextChange(R.id.myEditText)`.<br/>
If the same method handles multiple views, multiple view ids can be given in the following format: `@TextChange({R.id.myEditText, R.id.myOtherEditText})`.<br/>
If the view id is not set, the name of the method will be used to guess the view id.<br/>
<br/>
**Usage example:**
```java
@NActivity
public class MyActivity extends AnnotationActivity{
    // listen R.id.myEditText1 text change event.
    @TextChange
    void myEditText1TextChanged(){
        //TODO something after myEditText1 text change.
    }

    // listen R.id.myEditText2 text change event.
    @TextChange
    void myEditText2(){
        //TODO something after myEditText2 text change.
    }

    @TextChange(R.id.myEditText3)
    void onTextChangeed(){
        //TODO something after myEditText3 text change.
    }

    @TextChange({R.id.myEditText4,R.id.myEditText5})
    void twoEditTextsTextChangeed(){
        //TODO something after myEditText4 or myEditText5 text change.
    }
}
```
Parameter type can be int for View or String
```java
@TextChange
void myEditText1TextChanged(){
    //TODO something after myEditText1 text change.
}

@TextChange
void myEditText1TextChanged(View view){
    //TODO something after myEditText1 text change.
}

@TextChange
void myEditText1TextChanged(String text){
    //TODO something after myEditText1 text change, text is the string after change.
}

@TextChange
void myEditText1TextChanged(View view, String text){
    //TODO something after myEditText1 text change, text is the string after change.
}

@TextChange
void myEditText1TextChanged(String text, View view){
    //TODO something after myEditText1 text change, text is the string after change.
}

@TextChange
void myEditText1TextChanged(String beforeText, String afterText){
    //TODO something after myEditText1 text change.
    //The first text is the string before change.
    //Second text is the string before change.
}

@TextChange
void myEditText1TextChanged(View view, String beforeText, String afterText){
    //TODO something after myEditText1 text change.
    //The first text is the string before change.
    //Second text is the string before change.
}

@TextChange
void myEditText1TextChanged(String beforeText, View view, String afterText){
    //TODO something after myEditText1 text change.
    //The first text is the string before change.
    //Second text is the string before change.
}

@TextChange
void myEditText1TextChanged(String beforeText, String afterText, View view){
    //TODO something after myEditText1 text change.
    //The first text is the string before change.
    //Second text is the string before change.
}
```

