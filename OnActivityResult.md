`@OnActivityResult` is intended to be used on methods to receive results from an activity(or fragment) started with startActivityForResult(Intent, int).<br/>

The method may have multiple parameters :
* An `android.content.Intent` which will be the intent given in void `onActivityResult(int, int, Intent)`.
* An `android.os.Bundle` which will be the `intent.getExtras()`.
Any native, `android.os.Parcelable` or `java.io.Serializable` parameters annotated with `@OnActivityResult.Extra` which will be the extra put in the intent. The key of this extra is the value of the annotation `@OnActivityResult.Extra` if set or the name of the parameter

**Usage example:**
```java
@NActivity(R.layout.main)
public class MyActivity extends Activity{
    @OnActivityResult(REQUEST_CODE)
    void onResultOK(Intent data) {
        //TODO something when requestCode is REQUEST_CODE and
        //resultCode is android.app.Activity.RESULT_OK
    }

    @OnActivityResult(REQUEST_CODE2)
    void onResultOK(Bundle data) {
        //TODO something when requestCode is REQUEST_CODE2 and
        //resultCode is android.app.Activity.RESULT_OK
    }

    @OnActivityResult(value = REQUEST_CODE, resultCode = RESULT_CANCELED)
    void onResultCanceled(@OnActivityResult.Extra("name") String name) {
        //TODO something when requestCode is REQUEST_CODE and
        //resultCode is android.app.Activity.RESULT_CANCELED
    }

    @OnActivityResult(value = REQUEST_CODE2, resultCode = RESULT_CANCELED)
    void onResultCanceled() {
        //TODO something when requestCode is REQUEST_CODE2 and
        //resultCode is android.app.Activity.RESULT_CANCELED
    }
}
```

