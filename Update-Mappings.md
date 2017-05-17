Let’s put mappings operation much further.

Rabbits support updating mappings in code from file or pure Json string. There is a class, **MappingsSource**, representing a source of mappings. When update mappings, we use MappingsSource tell Rabbits where to find the new mappings.

```java
Rabbit.updateMappings(
	MainActivity.this,
	MappingsSource.fromJson("").fullyUpdate(false)
);
```

`fromJson(String)` accept a Json string, same format as one in assets path, which will be parsed. There are other from methods: `fromFile(String)` accepting a file path and `fromAssets()` which means load from assets mappings.json file.

`fullyUpdate(boolean)` configs whether override all current mappings, which means “replace”. The default value is **true**.