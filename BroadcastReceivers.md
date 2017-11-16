## **@NReceiver**
You can enhance your BroadcastReceiver with the `@NReceiver` annotation<br/>
<br/>
**Usage example:**
```java
@NReceiver
public class MyBroadcastReceiver extends BroadcastReceiver{

    @Override
    public void onReceive(Context context, Intent intent) {
        AnnotationHelp.onReceive(this, context, intent);
    }

    @ReceiverAction
    void onReceiverAction(){
    }
}
```
or
```java
@NReceiver
public class MyService extends AnnotationBroadcastReceiver{
    @ReceiverAction
    void onReceiverAction(){
    }
}
```
## **@ReceiverAction**
The method will be call when `@ReceiverAction` annotation parameter will be same to action.<br/>
If the `@ReceiverAction` annotation parameter not set,it will be call when intent action is null.<br/>
<br/>
Method annotated with `@ReceiverAction` may have the following parameters :<br/>
<br/>
* An `android.content.Context` which will be the context given in void `onReceive(Context, Intent)`.<br/>
* An `android.content.Intent` which will be the intent given in void `onReceive(Context, Intent)`.<br/>
* An `android.os.Bundle` which will be the `intent.getExtras()`.<br/>
* Any native, `android.os.Parcelable` or `java.io.Serializable` parameters annotated with `@ReceiverAction.Extra` which will be the extra put in the intent. The key of this extra is the value of the annotation `@ReceiverAction.Extra` if set or the name of the parameter<br/>
<br/>

**Usage example:**
```java
@ReceiverAction("BROADCAST_ACTION_NAME")
void onReceive(Intent intent) {
    //TODO something when action is BROADCAST_ACTION_NAME
}

@ReceiverAction("BROADCAST_ACTION_NAME2")
void onReceive(Bundle bundle, Context context) {
    //TODO something when action is BROADCAST_ACTION_NAME2
}

@ReceiverAction
void onReceive(@ReceiverAction.Extra("name") String name) {
    //TODO something when action is null
}

@ReceiverAction
void onReceive(Context context, @ReceiverAction.Extra("name") String name) {
    //TODO something when action is null
}
```