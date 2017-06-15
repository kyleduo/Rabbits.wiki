In previous section, you have seen the mappings.json file and you must notice there are some uppercase words as values of url. Yes, these are the name of pages.

When you create a new Activity in your project you annotated that class using `@Page` annotation and Rabbits will know how to find that Activity when navigation using url. Here is examples for Activity and Fragment:

```java
@Page(name = "TEST")
public class TestActivity extends BaseActivity {
}
```
> This Activity names **TEST**.

```java
@Page(name = "DUMP", type = PageType.FRAGMENT)
public class DumpFragment extends BaseFragment {
}
```
> This Fragment names **DUMP**.
> Fragments should have a type params so Rabbits knows it is a Fragment.

```java
@Page(name = "TEST_F", type = PageType.FRAGMENT, parent = "COMMON", intExtras = {"index", "1"})
public class TestFragment extends BaseFragment {
}
```
> This Fragment names **TEST_F** and it should be in the specific Activity named **COMMON**. When start **COMMON** Activity, an extra (optional) with “index” as key and integer 1 as value was also transferred to it.
> 
> If you need a parent Activity from a sub module, you need write like this `parent = "sub1.COMMON"`. `sub1` is the name of the sub module

All annotations was processed in compile phase so you don’t need worry about the runtime parse.