## **@SystemService**
The `@SystemService` annotation indicates that an activity field should be injected with the corresponding Android System service.<br/>
It is the same as calling the **Context.getSystemService()** method.<br/>
```java
@NActivity
public class MyActivity extends AnnotationActivity{
    @SystemService
    WindowManager windowManager;

    @SystemService
    LayoutInflater layoutInflater;

    @SystemService
    ActivityManager activityManager;

    @SystemService
    PowerManager powerManager;

    @SystemService
    AlarmManager alarmManager;

    @SystemService
    NotificationManager notificationManager;

    @SystemService
    KeyguardManager keyguardManager;

    @SystemService
    NotificationManager notificationManager;

    @SystemService
    LocationManager locationManager;

    @SystemService
    SearchManager searchManager;

    @SystemService
    SensorManager sensorManager;

    @SystemService
    StorageManager storageManager;

    @SystemService
    Vibrator vibrator;

    @SystemService
    ConnectivityManager cnnectivityManager;

    @SystemService
    WifiManager wifiManager;

    @SystemService
    AudioManager audioManager;

    @SystemService
    MediaRouter mediaRouter;

    @SystemService
    TelephonyManager telephonyManager;

    @SystemService
    SubscriptionManager subscriptionManager;

    @SystemService
    CarrierConfigManager carrierConfigManager;

    @SystemService
    InputMethodManager inputMethodManager;

    @SystemService
    UiModeManager uiModeManager;

    @SystemService
    DownloadManager downloadManager;

    @SystemService
    BatteryManager batteryManager;

    @SystemService
    JobScheduler jobScheduler;

    @SystemService
    NetworkStatsManager networkStatsManager;

    @SystemService
    UiModeManager uiModeManager;
}
```