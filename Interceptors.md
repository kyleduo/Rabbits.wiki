There are always some situations that can not be handled in common way. Rabbits support two level interceptors for you to deal with these special situation.

### Local Interceptor

In demo project, I create an interceptor in WebFragment and use it when check override loading:

```java
INavigationInterceptor webInterceptor = new INavigationInterceptor() {
	@Override
	public boolean intercept(Object from, Target target) {
		if (UriUtils.matchPath(target.getUri(), "/tobeintercepted")) {
			Rabbit.from(WebFragment.this)
					.to("demo://rabbits.kyleduo.com/test")
					.mergeExtras(target.getExtras())
					.clearTop()
					.start();
			return true;
		}
		return false;
	}
};

@Override
public boolean shouldOverrideUrlLoading(WebView view, String url) {
	boolean ret = Rabbit.from(WebFragment.this)
			.addInterceptor(webInterceptor)
			.tryTo(url)
			.start();
	if (ret) {
		return true;
	}
	if (url.startsWith("tel:")) {
		Intent intent = new Intent(Intent.ACTION_DIAL, Uri.parse(url));
		startActivity(intent);
		view.reload();
		return true;
	}
	return super.shouldOverrideUrlLoading(view, url);
}

```

This usage called local interceptor because it come into effects only when `addInterceptor` was called. If so, Rabbits look up all the Interceptors first before start the navigation and after matching the url. This give you a chance to intercept the process and do what you want before navigate to another page.

### Global Interceptor

Just like its name, global interceptor take effect in any navigation process. It is useful when you need to check permissions or authorization before navigation. Here is an example:

```java
Rabbit.addGlobalInterceptor(new INavigationInterceptor() {
    @Override
    public boolean intercept(Object from, Target target) {
        if (target.getUri().getPath().startsWith("/user")) {
            if (/* hasn't log in */) {
				  /* open login page */
                return true;
            }
            return false;
        }
    }
});
```