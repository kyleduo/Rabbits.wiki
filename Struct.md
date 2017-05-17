In this section, we’ll talk about the struct and blueprint of Rabbits. You will learn how Rabbits find a page and start it using an url string and why I design like that.
> By default, Rabbits implement Activity navigation only, since Fragment navigation can be various along other apps. So we use Activity for example, Fragment navigation has the same blueprint and just differ in the last part.

### Two phases.
There are mainly two phases when parse an url to Activity:
1. Find a **page name** whose url the given **url** can match, using mappings.
2. Use the page name to reflect a **method** in generated Router class. This method will return an **Activity class** for building an Intent.

The second phase can not change after project was built so the page name and Activity class were tight together. However the mappings in the first phase, can be updated dynamically, so the first phase is **flexible**.

I design Rabbits like this rather than directly from url to Activity class mainly in consideration of the usability and flexibility. With mappings.json, you can manage your router just in one place and the first phase of parsing enable developers to update mappings anytime so you can change the behavior.

### Router class
Rabbits compiler process all the annotations in compile phase and generate Router class. This class contains such methods that have page name related method name and can return corresponding Activity class object for building an certain Intent.

Here is an example from Demo:

```java
public final class Router {
  public static final Class routeTest() {
    return TestActivity.class;
  }

  public static final DumpFragment routeDump() {
    return new DumpFragment();
  }

  public static final AbstractNavigator routeTestF() {
    android.os.Bundle bundle = new android.os.Bundle();
    bundle.putInt("index", 1);
    Target target = new Target(null);
    target.setTo(routeCommon());
    target.setExtras(bundle);
    return new DefaultNavigator(null, target, null);
  }

  public static final TestFragment obtainTestF() {
    return new TestFragment();
  }

	/* other methods */
}
```

These four methods relates to last section’s example. Methods has `obtain` prefix will be talked about later.

`routeXxx` methods will be used commonly when you start an Activity or Fragment. The returned object will be used by Navigator.

### Navigator
Navigator focus on how to perform a navigation. This is where `startActivity` was called. For now you just need to know the whole process.