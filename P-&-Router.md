Rabbits will generate two files in single module mode. **P.java** and **Router.java**.

### P.java
Always type raw urls in code is not an elegant thing. Rabbits knows about that and generate P.java for you. P.java is generated according to mappings.json, using page name for field name and url for the value. So you can use **P.SOME_PAGE** to navigate. Here is an example:

```java
// P.java

public final class P {
  public static final String DUMP = "demo://rabbits.kyleduo.com/test";

  public static final String TEST(String testing) {
    return String.format("demo://rabbits.kyleduo.com/test/%s", testing);
  }

  public static final String SECOND(long id) {
    return String.format("demo://rabbits.kyleduo.com/second/%d", id);
  }
}
```

If your url pattern was written in **REST** style, Rabbits will generate a **static method** which accept REST params rather than a field. So when you use that method, you can know how to pass params.

Usage side:

```java
Rabbit.from(TestFragment.this)
		.to(P.SECOND(new Random().nextInt(10)))
		.start();

Rabbit.from(MainActivity.this)
	    .to(P.DUMP)
	    .mergeExtras(target.getExtras())
	    .start();
```
> Just focus on statements about P.

P.java will enormously save your time and reduce errors.

### Router.java
You’ve met Router.java in Struct section. Router class holds thus methods that can connect page names and page components.

Activities just have `routeXxx` methods which return XxxActivity.class. How does Rabbits convert page name to method name?

When encounter a page name, Rabbits separate that as string using **_** character, and reassemble them using Camel-Case rule and then add prefix to that. “DUMP” will be converted to “routeDump” and “DUMP_PAGE” will be converted to “routeDumpPage”.

Since Activity class names are used without hard coded, so their names are Pro-Guard free.