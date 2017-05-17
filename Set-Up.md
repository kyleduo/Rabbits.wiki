### Initialize
Rabbits uses RConfig object to initialize. RConfig holds the options Rabbits will use in it’s set-up phase. Here is an example from Demo project:

```java
RConfig config = RConfig.get()
        .scheme("demo")
        .defaultHost("rabbits.kyleduo.com")
        .forceUpdatePersist(BuildConfig.DEBUG)
        .navigatorFactory(new DemoNavigatorFactory());
Rabbit.init(config);
```

There are some options you may want to know their meanings.
* **scheme:** Rabbits uses custom scheme besides http or https. And it has method to handle http urls by convert it to custom scheme. We’ll talk about that later.
* **default host:** Rabbits support partial urls so we need this options to enable Rabbits to assemble the full url.
* **force update persist:** Rabbits has it’s mapping update strategy for updating and cache. When force-update-persist is set true, Rabbits always read from assets and update local persisted cache file. This options can always be true under development since you may usually update the mappings file and you want then mappings to be updated every build.
* **navigator factory:** Navigator factory generates Navigator objects handling the actual navigation operation. This is nullable, and if you do not set, a default one will be used. We’ll talk about navigation later. You just need to know the RConfig part for now.

### Mappings
After initialize, we can setup the mappings from assets or cache file.

```java
Rabbit.setup(this);
```

Or async option:

```java
Rabbit.asyncSetup(this, new MappingsLoaderCallback() {
    @Override public void onMappingsLoaded(MappingsGroup mappings) { }
    @Override public void onMappingsLoadFail() { }
    @Override public void onMappingsPersisted(boolean success) { }
});
```

These two ways behave same beside the second one runs in work thread and will not block the UI thread. But since all the navigation works after Rabbits was set-up properly, so you need make sure not to perform navigation in set-up durations.

Here is an example of mappings.json file from Demo project:

```json
{
  "allowed_hosts": [
    "allowed.kyleduo.com"
  ],
  "mappings": {
    "demo://rabbits.kyleduo.com": "MAIN",
    "demo://rabbits.kyleduo.com/test": "TEST",
    "demo://rabbits.kyleduo.com/test/listing": "LISTING",
    "demo://rabbits.kyleduo.com/test/{testing}": "TEST",
    "demo://rabbits.kyleduo.com/test_fragment": "TEST_F",
    "demo://rabbits.kyleduo.com/second/{id:l}": "SECOND",
    "demo://rabbits.kyleduo.com/common": "COMMON",
    "demo://rabbits.kyleduo.com/dump": "DUMP",
    "demo://rabbits.kyleduo.com/web": "WEB",
    "demo://rabbits.kyleduo.com/crazy/{name:s}/{age:i}/{finish:b}/end": "CRAZY"
  }
}
```
> Put this file in assets folder.