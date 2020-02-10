Interactor is linking viewmodel to activity and fragment.
First and `@Interactor` on model.
```java
@Interactor
public class MyClass{}
```
There will auto create `MyClassInteractor`.
Add the interactor in yout viewmodel and add `@Published`.
```java
@NViewModel
public class MyViewModel extends ViewModel{
    @Published
    public MyClassInteractor myClassInteractor;
}
```
Then add `@Subscribe` in activity or fragment.
```java
@NActivity
public class MyActivity extends Activity{
    @Subscribe(viewmode = MyViewModel.class)
    public void myClassInteractor(MyClass myClass){
    }
}
```
The Subscribe method name should be same to viewmodel field name.
Or use `@Named` designation.
```java
@NActivity
public class MyActivity extends Activity{
    @Subscribe(viewmode = MyViewModel.class)
    @Named("myClassInteractor")
    public void onMyClassUpdate(MyClass myClass){
    }
}
```
