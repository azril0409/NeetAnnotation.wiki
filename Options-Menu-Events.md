You can easily add options menu support in your app, with the `@NToolBar`, `@OptionsMenu`, `@OptionsItem` annotations.<br/>
<br/>
* `@NToolBar` lets you specify the menu resource to use in toolbar<br/>
* `@OptionsMenu` lets you specify the menu resource to use<br/>
* `@OptionsItem` marks methods that receives menu selection events<br/>
<br/>

The view id can be set in the annotation parameter, ie `@OptionsItem(R.id.myMenuItem).`<br/>
If the same method handles multiple views, multiple view ids can be given in the following format: `@OptionsItem({R.id.myMenuItem, R.id.myOtherMenuItem})`.<br/>
If the view id is not set, the name of the method will be used to guess the view id.<br/>
All methods may have zero or one MenuItem parameter.<br/>
<br/>
**Usage example:**
```java
@NActivity
@OptionsMenu(R.menu.myMenu)
public class MyActivity extends AnnotationActivity{
    // listen R.id.myMenuItem1 selecte event.
    @OptionsItem
    void myMenuItem1Selected(){
       //TODO something when myMenuItem1 selecte event.
    }

    // listen R.id.myMenuItem2 selecte event.
    @OptionsItem
    void myMenuItem2(){
       //TODO something when myMenuItem2 selecte event.
    }

    @OptionsItem(R.id.myMenuItem3)
    void onMenuItemSelected(){
       //TODO something when myMenuItem3 selecte event.
    }

    @OptionsItem({R.id.myMenuItem4,R.id.myMenuItem5})
    void twoMenuItemsSelected(){
       //TODO something when myMenuItem4 or myMenuItem5 selecte event.
    }
}
```
Or use toolBar example:
```java
@NActivity
@NToolBar(resId = R.id.toolBar , menuId = R.menu.myMenu)
public class MyActivity extends AnnotationActivity{
    // listen R.id.myMenuItem1 selecte event.
    @OptionsItem
    void myMenuItem1Selected(MenuItem menuItem){
       //TODO something when myMenuItem1 selecte event.
    }

    // listen R.id.myMenuItem2 selecte event.
    @OptionsItem
    void myMenuItem2(MenuItem menuItem){
       //TODO something when myMenuItem2 selecte event.
    }

    @OptionsItem(R.id.myMenuItem3)
    void onMenuItemSelected(MenuItem menuItem){
       //TODO something when myMenuItem3 selecte event.
    }

    @OptionsItem({R.id.myMenuItem4,R.id.myMenuItem5})
    void twoMenuItemsSelected(MenuItem menuItem){
       //TODO something when myMenuItem4 or myMenuItem5 selecte event.
    }
}
```