All `@ResXXX` annotations indicate the field should be injected with the corresponding Android resource from `res `folder.<br/>
The resource id can be set in the annotation parameter, ie `@ResString(R.string.hello_word)`.<br/>
If the resource id is not set, the name of the field will be used.<br/>

## **@ResString**
The `@ResString` annotation can be used to retrieve string resources.
```java
@NActivity
public class MyActivity extends AnnotationActivity{
  // Injects R.string.hello_word
  @ResString
  String hello_word;

  // Injects R.string.hello_word
  @ResString("hello_word")
  String helloWord;

  // Injects android.R.string.hello_word
  @ResString("hello_word", resPackage = "android")
  String helloWord2;
}
```
## **@ResStringArray**
The `@ResStringArray` annotation can be used to retrieve string-array resources.
```java
@NActivity
public class MyActivity extends AnnotationActivity{
  // Injects R.array.phoneTypes
  @ResStringArray
  String[] phoneTypes;

  // Injects R.array.phoneTypes
  @ResStringArray("phoneTypes")
  String[] phoneTypes2;

  // Injects android.R.array.phoneTypes
  @ResStringArray("phoneTypes", resPackage = "android")
  String[] phoneTypes3;
}
```
## **@ResBoolean**
The `@ResBoolean` annotation can be used to retrieve bool resources.
```java
@NActivity
public class MyActivity extends AnnotationActivity{
  // Injects R.bool.is_enabled
  @ResBoolean
  String is_enabled;

  // Injects R.bool.is_enabled
  @ResBoolean("is_enabled")
  String isEnabled;

  // Injects android.R.bool.is_enabled
  @ResBoolean("is_enabled", resPackage = "android")
  String isEnabled2;
}
```
## **@ResDimen**
The `@ResDimen` annotation can be used to retrieve dimen resources.
```java
@NActivity
public class MyActivity extends AnnotationActivity{
  // Injects android.R.dimen.app_icon_size
  @ResDimen
  float app_icon_size;

  // Injects android.R.dimen.app_icon_size
  @ResDimen("app_icon_size")
  float appIconSize;

  // Injects android.R.dimen.app_icon_size
  @ResDimen("app_icon_size", resPackage = "android")
  float appIconSize2;
}
```
## **@ResInt**
The `@ResInt` annotation can be used to retrieve integer resources.
```java
@NActivity
public class MyActivity extends AnnotationActivity{
  // Injects R.integer.config_longAnimTime
  @ResInt
  int config_longAnimTime;

  // Injects R.integer.config_longAnimTime
  @ResInt("config_longAnimTime")
  int configLongAnimTime;

  // Injects android.R.integer.config_longAnimTime
  @ResInt("config_longAnimTime", resPackage = "android")
  int configLongAnimTime2;
}
```
## **@ResIntArray**
The `@ResIntArray` annotation can be used to retrieve integer-array resources.
```java
@NActivity
public class MyActivity extends AnnotationActivity{
  // Injects R.array.array
  @ResIntArray
  int[] array;

  // Injects R.array.array
  @ResIntArray("array")
  int[] array2;

  // Injects android.R.array.array
  @ResIntArray("array", resPackage = "android")
  int[] array3;
}
```
## **@ResColor**
The `@ResColor` annotation can be used to retrieve color resources.
```java
@NActivity
public class MyActivity extends AnnotationActivity{
  // Injects R.color.background_light
  @ResColor
  float background_light;

  // Injects R.color.background_light
  @ResColor("background_light")
  float backgroundLight;

  // Injects R.color.background_light
  @ResColor("background_light", resPackage = "android")
  float backgroundLight2;
}
```
## **@ResDrawable**
The `@ResDrawable` annotation can be used to retrieve drawable resources.
```java
@NActivity
public class MyActivity extends AnnotationActivity{
  // Injects R.drawable.ic_menu_add
  @ResDrawable
  Drawable icMenuAdd;

  // Injects R.drawable.ic_menu_add
  @ResDrawable("ic_menu_add")
  Drawable icMenuAdd2;

  // Injects android.R.drawable.ic_menu_add
  @ResDrawable("ic_menu_add", resPackage = "android")
  Drawable icMenuAdd3;
}
```
## **@ResAnimation**
The `@ResAnimation` annotation can be used to retrieve animation resources.
```java
@NActivity
public class MyActivity extends AnnotationActivity{
  // Injects R.anim.fade_in
  @ResAnimation
  Animation fade_in;

  // Injects R.anim.fade_in
  @ResAnimation("fade_in")
  Animation fadeIn;

  // Injects android.R.anim.fade_in
  @ResAnimation("fade_in", resPackage = "android")
  Animation fadeIn2;
}
```
## **@ResLayoutAnimation**
The `@ResLayoutAnimation` annotation can be used to retrieve layout-animation resources.
```java
@NActivity
public class MyActivity extends AnnotationActivity{
  // Injects R.anim.fade_in
  @ResLayoutAnimation
  LayoutAnimationController fade_in;

  // Injects R.anim.fade_in
  @ResLayoutAnimation("fade_in")
  LayoutAnimationController fadeIn;

  // Injects android.R.anim.fade_in
  @ResLayoutAnimation("fade_in", resPackage = "android")
  LayoutAnimationController fadeIn2;
}
```
***
[Home](/azril0409/NeetAnnotation/wiki)