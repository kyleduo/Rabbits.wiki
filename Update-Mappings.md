### Load Strategy

When you setup Rabbits in the App entrance, Rabbits load mappings from `MappingsSource.getDefault();`. When use this, Rabbits first check whether has the latest cache file by compare project's **version code** and cached one. If version code from application is larger than the cache file, probably app just updated, Rabbits load from assets and update the cache file. If the version code from cache file is larger, just load from the cache file.

This is the default strategy. If you need update cache every **LAUNCH** without change the version code, invoke `forceUpdatePersist(true)` on `RConfig` when set-up.

### Update

Rabbits also support updating mappings in code from file or pure Json string. There is a class, **MappingsSource**, representing a source of mappings. When update mappings, we use MappingsSource tell Rabbits where to find the new mappings.

```java
Rabbit.updateMappings(
	MainActivity.this,
	MappingsSource.fromJson("").fullyUpdate(false)
);
```

`fromJson(String)` accept a Json string, same format as one in assets path, which will be parsed. There are other from methods: `fromFile(String)` accepting a file path and `fromAssets()` which means load from assets mappings.json file.

`fullyUpdate(boolean)` configs whether override all current mappings, which means “replace”. The default value is **true**.