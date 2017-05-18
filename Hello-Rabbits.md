Before we talking about how to integrate Rabbits properly, Let’s have a brief of the pattern of code when navigating with Rabbits.

```java
Rabbit.from(MainActivity.this)
	.to("demo://rabbits.kyleduo.com/test")
	.start();
```

As you can see, the pattern is very like human language logic. If you want to go somewhere, you can describe this thought or intent that you want to go **from** somewhere **to** somewhere else and you just **start** your action.

**FROM** and **TO** are components of Rabbits’ navigation. FROM can be an Activity or a Fragment object. and TO should be an URL string properly contained in mappings.json. So you go from one Activity or Fragment to whether another Activity or Fragment represented by an URL string.

Rabbits supports several url formats:
* **"demo://rabbits.kyleduo.com/test"** : full format
* **"demo:///test"** : without host
* **"/test"** : path
* **"test"** : simple path