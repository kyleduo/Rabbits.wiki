### Arguments

Passing arguments is very close to that with intent. Here is an example:

```java
Rabbit.from(TestFragment.this)
		.to(P.TEST)
      .putExtra("testing", "test value")
		.start();
```

Just invoke `putExtra(String, ?)` following `to(String)`. There are many putXxx methods just like Bundle of Intent.

Besides, P class will contain some methods if there are some REST style url pattern. When use those methods, things becomes more easier.

```java
Rabbit.from(TestFragment.this)
		.to(P.SECOND(new Random().nextInt(10)))
		.start();
```

Both developer and compiler knows what arguments is need in this navigation, so there will be less typo.

### Intent Flags

Rabbits supports Intent flags, and use it is quite simple. Just look at an example:

```java
Rabbit.from(TestActivity.this)
		.to("")
		.clearTop()
		.start();
```

`clearTop()` will add `Intent.FLAG_ACTIVITY_CLEAR_TOP` flag to this navigation. There are other 2 shortcut methods `newTask` and `broughtToFront`. Besides these, you can use `addIntentFlags(int)` or `setIntentFlags(int)` to further customize.

Things become a little complex when you want to specific intent flags when open a page from webview using url. Rabbits provides a query key named `rabbitsMode` and two preset value `clearTop` and `newTask`. If url contains `rabbitsMode` query and `clearTop` or `newTask` were included in it’s value, Rabbits add there corresponding flags automatically.