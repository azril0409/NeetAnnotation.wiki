## @NViewModel
You can enhance your ViewModel or AndroidViewModel with the `@NViewModel` annotation.<br/>
<br/>
**Usage example:**
```java
@NBean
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