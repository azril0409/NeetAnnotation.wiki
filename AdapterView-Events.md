## **AdapterView Events**
The `@ItemClick` `@ItemLongClick` `@ItemSelect` annotation indicates that a method must be called when the corresponding adapter view event.<br/>
All methods may have one or two parameters.<br/>
The view id can be set in the annotation parameter, ie `@ItemClick(R.id.myListView)`.<br/>
If the same method handles multiple views, multiple view ids can be given in the following format: `@ItemClick({R.id.myListView, R.id.myOtherListView})`.<br/>
If the view id is not set, the name of the method will be used to guess the view id.<br/>

**Usage example:**
```java
@NActivity
public class MyActivity extends AnnotationActivity{
    // listen R.id.myListView1 item click event
    @ItemClick
    void myListView1ItemClicked(int position){
        //TODO something when myListView1 item click
    }

    // listen R.id.myListView2 item click
    @ItemClick
    void myListView2(int position){
        //TODO something when myListView2 item click
    }

    @ItemClick(R.id.myListView3)
    void onItemClicked(int position){
        //TODO something when myListView3 item click
    }

    @ItemClick({R.id.myListView4,R.id.myListView5})
    void twoListViewsItemClicked(int position){
        //TODO something when myListView4 or myListView5 item click
    }
}
```
parameter type can be int for position or your item class
```java
@ItemClick
void myListView1ItemClicked(int position){
    //TODO something when myListView1 item click
}

@ItemClick
void myListView1ItemClicked(MyItem item){
    //TODO something when myListView1 item click
}

@ItemClick
void myListView1ItemClicked(View view, int position){
    //TODO something when myListView1 item click
}

@ItemClick
void myListView1ItemClicked(View view, MyItem item){
    //TODO something when myListView1 item click
}

@ItemClick
void myListView1ItemClicked(int position, View view){
    //TODO something when myListView1 item click
}

@ItemClick
void myListView1ItemClicked(MyItem item, View view){
    //TODO something when myListView1 item click
}
```

