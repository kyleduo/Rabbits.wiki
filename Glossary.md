### Rabbits
Name of this project, obviously. We do not use this key works actually in developing.

### Rabbit
Class name. Entry point when using Rabbits.

### Page
Concept. Ether an Activity or a Fragment. A page can be navigate to is represented by one or many url patterns. A page MUST has an unique name which used when matching a url.

### Page Name
Concept. Name of a page. Unique through project. UPPER\_CASE and UNDER\_LINE is recommended.

### mappings.json
File. This is where the router mappings exits, it should be placed in assets folder. If you use Rabbits in multi-module mode, there should be only one mappings.json file in one module and other modules besides the host module should be named as “mapping_xxx.json” rather than “mappings.json” since gradle will merge all assets in one place and same name would not be accepted.
In this wiki, “mappings.json” means the collection of all the “mappings_xxx.json” files.