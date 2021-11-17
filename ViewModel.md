## @NViewModel
You can enhance your ViewModel or AndroidViewModel with the `@NViewModel` annotation.<br/>
The parameter  **isSingle** is true, that mean the viewmodel instance will be single in the app.
<br/>
**Usage example:**
```java
@NViewModel
public class MyViewModel extends AndroidViewModel{
    public MyViewModel(Application application){
        super(Application);
    }
}
```
```java
@NActivity
public class MyActivity extends AnnotationActivity{
    @ViewModelOf
    MyViewModel myViewModel;
}
```
***
[Home](/azril0409/NeetAnnotation/wiki)