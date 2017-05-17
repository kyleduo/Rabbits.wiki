Rabbits supports multiple module project. When you have more than one module in your project, you need to do these.

1. Find one entry class in each module and add **@Module** annotation.
2. In sub module, add `name` and `standalone` properties in @Module. Name is the name of this module, lower-case is suggested; standalone has true for default value and you need set it to false in sub module.
3. In host module, add `subModules = {}` property and write in all your sub module names.
4. Rename mappings.json in sub module to **mappings_xxx.json**.

Re-build your project and you can use Rabbits as usual. Just remind that **P** class in each module has different name, related to sub module name. If you have a sub module named “sub1”, there will be a **P_SUB1** class.

In sub module, you can not access other module’s P class because of the direction of dependences. However you can access all sub module’s P class in host module.

`standalone` property gives you possibility to build and run sub module directly to improve development efficiency. You can find out how to switch standalone mode automatically in Demo project, there is a sub-module in that project.