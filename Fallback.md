With Rabbits, navigation depends on mappings. But you need a fallback when there are something wrong.

### NotFoundHandler

When Rabbits got an url but can not find a match in mappings, it will try to deliver the target to NotFoundHandler. NotFoundHandler was also created by NavigatorFactory.

When use it, you need to override some methods. In general, you will need open the url in browser or webview or display a not found page or alert an error in NotFoundHandler. This is how DemoNotFoundHandler handle the start operation:

```java
@Override
protected boolean handleStart(int requestCode) {
    String httpUrl = mTarget.getUri().buildUpon().scheme(HTTP_SCHEME).build().toString();
    AbstractNavigator navigator = Rabbit.from(mFrom)
            .to("/web")
            .putExtra("url", httpUrl)
            .target(mTarget);
    if (requestCode >= 0) {
        navigator.startForResult(requestCode);
    } else {
        navigator.start();
    }
    return false;
}
```

### tryTo

Different from `to()`, Rabbits provides another method `tryTo()` for situations that you do not need the NotFoundHandler mechanism. This is useful when you need to check whether should override loading in webview.

```java
boolean ret = Rabbit.from(WebFragment.this)
			.tryTo(url)
			.start();
```

`ret` will be false when Rabbits can not find the page matching given url.