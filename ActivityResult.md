`@ActivityResult` is intended to be used on methods to receive results from an activity(or fragment)<br/>

* StartActivityForResult
* StartIntentSenderForResult
* RequestMultiplePermissions
* RequestPermission
* TakePicturePreview
* TakePicture
* CaptureVideo - An ActivityResultContract to take a video saving it into the provided content-Uri.
* PickContact
* GetContent
* GetMultipleContents
* OpenDocument
* OpenMultipleDocuments
* OpenDocumentTree
* CreateDocument

**Usage example:**
```java
@NActivity
public class MyActivity extends Activity{
    void startSecondActivity(){
        Intent intent = new Intent(this, SecondActivity.class);
        new MyActivity_.Launcher(this).launchForOnResultOK(intent);
    }

    void requestPermission(){
        new MyActivity_.Launcher(this).launchForOnRequestPermissionResult(android.Manifest.permission.BLUETOOTH);
    }

    @ActivityResult
    void onResultOK(Bundle data) {
    }

    @ActivityResult(RESULT_CANCELED)
    void onResultCanceled(@OnActivityResult.Extra("name") String name) {
    }

    @ActivityResult(contract = ActivityResult.Contract.RequestPermission)
    void onRequestPermissionResult(boolean result) {
    }
}
```

