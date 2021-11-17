## **@ViewById**
**@ViewById** annotation is the same as calling the findViewById() method.<br/>
The view id can be set in the annotation parameter, ie @ViewById(R.id.text1).<br/>
If the view id is not set, the name of the field will be used. 
```java
@NActivity (R.layout.main)
public class MyActivity extends AnnotationActivity{
    // Injects R.id.text1
    @ViewById("text1")
    TextView textView;

    // Injects android.R.id.text2
    @ViewById(resPackage = "android")
    TextView text2;
}
```
***
[Home](/azril0409/NeetAnnotation/wiki)