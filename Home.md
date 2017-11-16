**Introduction**<br/>
This is the library to simplifying your android code.
# **Recipes**
## **Enhanced**
* How to enhance [Activities](https://github.com/azril0409/NeetAnnotation/wiki/Activities)<br>
* How to enhance [Application](https://github.com/azril0409/NeetAnnotation/wiki/Application)<br>
* How to enhance [Fragments](https://github.com/azril0409/NeetAnnotation/wiki/Fragments)<br>
* How to enhance [Services](https://github.com/azril0409/NeetAnnotation/wiki/Services)<br>
* How to enhance [BroadcastReceivers](https://github.com/azril0409/NeetAnnotation/wiki/BroadcastReceivers)<br>
* How to enhance [custom views](https://github.com/azril0409/NeetAnnotation/wiki/custom-views)<br>
* How to enhance [custom classes](https://github.com/azril0409/NeetAnnotation/wiki/custom-classes)<br>

## **Injecting**
* How to inject [ViewById](https://github.com/azril0409/NeetAnnotation/wiki/ViewById)<br>
* How to inject [Resources](https://github.com/azril0409/NeetAnnotation/wiki/Resources)<br>
* How to inject [Intent Extras](https://github.com/azril0409/NeetAnnotation/wiki/intent-extras)<br>
* How to inject [Android System Services](https://github.com/azril0409/NeetAnnotation/wiki/android-system-services)<br>

## **Event**
* Listening to [click & long click events](https://github.com/azril0409/NeetAnnotation/wiki/Click-Events)<br>
* Listening to [AdapterView events](https://github.com/azril0409/NeetAnnotation/wiki/AdapterView-Events)<br>
* Listening to [touch events](https://github.com/azril0409/NeetAnnotation/wiki/Touch-Events)<br>
* Listening to [text change events](https://github.com/azril0409/NeetAnnotation/wiki/Text-Change-Events)<br>
* Listening to [Options Menu events](https://github.com/azril0409/NeetAnnotation/wiki/Options-Menu-Events)<br>
* Listening to [Focus & Checked Change events](https://github.com/azril0409/NeetAnnotation/wiki/Checked-Change-Events)<br>

## **Other**
* How to handle [Activity results](https://github.com/azril0409/NeetAnnotation/wiki/OnActivityResult)<br>
* How to use the simple [Rest API](https://github.com/azril0409/NeetAnnotation/wiki/Rest-API)<br>
* How to use [SharedPreferences](https://github.com/azril0409/NeetAnnotation/wiki/SharedPreferences)<br>
* How to use [HandlerService](https://github.com/azril0409/NeetAnnotation/wiki/HandlerService)<br>
<br>

**Code sample (for Java)**
```Java
@ThreadHandler
interface MainHander{
    @NotProguard
    void doSomeThingInBackground();
    @NotProguard
    void showResultInUIThread(String newText);
}

@NActivity(R.layout.activity_main)
public class MainActivity extends AnnotationActivity {
    @ViewById(R.id.textView)
    TextView textView;
    @HandlerService
    MainHander mainHander;

    @Click(R.id.submit)
    void submit() {
         mainHander.doSomeThingInBackground();
    }

    @Background
    void doSomeThingInBackground(){
        mainHander.showResultInUIThread("Hello, Android");
    }

    @UIThread
    void showResultInUIThread(String newText){
        textView.setText(newText);
    }
}
```
**Code sample (for Kotlin)**
```Kotlin
@ThreadHandler
interface MainHander{
    @NotProguard
    fun doSomeThingInBackground()
    @NotProguard
    fun showResultInUIThread(newText:String)
}

@NActivity(R.layout.activity_main)
class MainActivity :AnnotationActivity() {
    @ViewById(R.id.textView)
    lateinit var textView:TextView
    @HandlerService
    lateinit var mainHander:MainHander 

    @Click(R.id.submit)
    fun submit() {
         mainHander.doSomeThingInBackground()
    }

    @Background
    fun doSomeThingInBackground(){
        mainHander.showResultInUIThread("Hello, Android")
    }

    @UIThread
    fun showResultInUIThread(newText:String){
        textView.text = newText
    }
}
```