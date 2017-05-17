A target object contains all informations of a navigation target. Let’s look inside:

```java
public class Target {
    private Uri mUri;
    private String mPage;
    private int mFlags;
    private boolean mFinishPrevious;
    private Bundle mExtras;
    private Object mTo;
    private int[] mTransitionAnimations;
}
```

So this is how Rabbits describe an navigation target.
* **mUri:** the Uri object.
* **mPage:** page name.
* **mFlags:** intent flags.
* **mFinishPrevious:** whether should finish previous page when start new page.
* **mExtras:** params.
* **mTo:** target object. Class object for Activity target and Fragment object for Fragment target.
* **mTransitionAnimations:** just like it is named.

Target is used not just inside Rabbits framework. You may want to customize or extend Rabbits capacity so you will use Target too.