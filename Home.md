**Introduction**<br/>
This is the library to simplifying your android code.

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