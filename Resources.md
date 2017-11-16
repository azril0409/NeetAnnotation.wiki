All `@ResXXX` annotations indicate the field should be injected with the corresponding Android resource from `res `folder.<br/>
The resource id can be set in the annotation parameter, ie `@ResString(R.string.hello_word)`.<br/>
If the resource id is not set, the name of the field will be used.<br/>

## **@ResString**
The `@ResString` annotation can be used to retrieve string resources.
```java
@NActivity
public class MyActivity extends AnnotationActivity{
  @ResString(R.string.hello_word)
  String mHelloWwordString;

  @ResString
  String hello_word;
}
```
## **@ResStringArray**
The `@ResStringArray` annotation can be used to retrieve string-array resources.
```java
@NActivity
public class MyActivity extends AnnotationActivity{
  @ResStringArray(R.array.array)
  String[] mStringArray;

  @ResStringArray
  String[] array;
}
```
## **@ResBoolean**
The `@ResBoolean` annotation can be used to retrieve bool resources.
```java
@NActivity
public class MyActivity extends AnnotationActivity{
  @ResBoolean(R.bool.is_enabled)
  String mIsEnabled;

  @ResBoolean
  String is_enabled;
}
```
## **@ResDimen**
The `@ResDimen` annotation can be used to retrieve dimen resources.
```java
@NActivity
public class MyActivity extends AnnotationActivity{
  @ResDimen(R.dimen.activity_horizontal_margin)
  float mHorizontalMargin;

  @ResDimen
  float activity_horizontal_margin;
}
```
## **@ResInt**
The `@ResInt` annotation can be used to retrieve integer resources.
```java
@NActivity
public class MyActivity extends AnnotationActivity{
  @ResInt(R.integer.value)
  int mValue;

  @ResInt
  int value;
}
```
## **@ResIntArray**
The `@ResIntArray` annotation can be used to retrieve integer-array resources.
```java
@NActivity
public class MyActivity extends AnnotationActivity{
  @ResIntArray(R.array.array)
  int[] mIntegerArray;

  @ResIntArray
  int[] array;
}
```
## **@ResColor**
The `@ResColor` annotation can be used to retrieve color resources.
```java
@NActivity
public class MyActivity extends AnnotationActivity{
  @ResColor(R.color.backgroundColor)
  float mBackgroundColor;

  @ResColor
  float backgroundColor;
}
```
## **@ResDrawable**
The `@ResDrawable` annotation can be used to retrieve drawable resources.
```java
@NActivity
public class MyActivity extends AnnotationActivity{
  @ResDrawable(R.drwable.background)
  Drawable mBackground;

  @ResDimen
  Drawable background;
}
```
## **@ResAnimation**
The `@ResAnimation` annotation can be used to retrieve animation resources.
```java
@NActivity
public class MyActivity extends AnnotationActivity{
  @ResAnimation(R.anim.fadein)
  Animation mFadein;

  @ResAnimation
  Animation fadein;
}
```
## **@ResLayoutAnimation**
The `@ResLayoutAnimation` annotation can be used to retrieve layout-animation resources.
```java
@NActivity
public class MyActivity extends AnnotationActivity{
  @ResLayoutAnimation(R.anim.fadein)
  LayoutAnimationController mFadein;

  @ResLayoutAnimation
  LayoutAnimationController fadein;
}
```
