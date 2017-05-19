There are some other features of Rabbits.

### Version

Rabbits uses version code of your project to decide whether update the cache file. But you probably want to update mappings later from your app server. Rabbits provide a `version` param in mappings.json, with that you can query version of current mappings and check update from your server.

When merge updated mappings, Rabbits uses the latest one for the final mappings and cache it.

### finishPrevious(boolean)

This is a method of `AbstractNavigator`. Before invoke `start()` or `startForResult()`, invoke this method can configure whether finish previous page after start the new page. If you open B from A and set finishPrevious to true, after B opened, A would finished.