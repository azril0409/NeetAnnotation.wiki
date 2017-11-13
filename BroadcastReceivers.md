## @NReceiver

You can enhance your BroadcastReceiver with the @NReceiver annotation<br/>
```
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
```
@NReceiver
public class MyService extends AnnotationBroadcastReceiver{
    @ReceiverAction
    void onReceiverAction(){
    }
}