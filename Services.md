## **@NService**
You can enhance your Service with the `@NService` annotation.<br/>
Its value parameter will return on `onStartCommand`.<br/>
<br/>
**Usage example:**
```java
@NService
public class MyService extends Service{
    @StartAction
    void onStartAction(){
    }
}
```
If want to get intent parameters.
Use `StartAction.Extra`
```java
@NService
public class MyService extends AnnotationService{
    @StartAction
    void onStartAction(@StartAction.Extra("TEXT") text:String){
    }
}
```
In manifest.xml 
```xml
<manifest>
    <application>
        <service android:name="con.example.MyService_" />
    </application>
</manifest>
```
Start service method use
```java
MyService_.IntentBuilder(content).startService()
```
***
[Home](/azril0409/NeetAnnotation/wiki)