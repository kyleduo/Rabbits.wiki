Generally, We **start** a page. But Rabbits can also just return the target components and you can do what you want. There are 3 combinations you can use for navigation.

* `to().start()`
* `tryTo().start()`
* `obtain().obtain()`

#### `to().start()`

General situation.

#### `tryTo().start()`

Just return false when Rabbits can not find matching page. Will talk about it later.

#### `obtain().obtain()`

Obtain the target component. If it is Activity, `obtain()` will return an intent pointing to that.