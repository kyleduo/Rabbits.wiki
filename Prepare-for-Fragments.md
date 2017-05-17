Fragment is useful and you may want to use it for page implementation in your project. Rabbits supports Fragment by providing an annotation type. But you need to do more work before you can use it.

Demo project provides an example of using Fragment. To let Rabbits can use Fragment, Demo project did these work:

1. Create DemoNavigator extends DefaultNavigator.
2. Create **CommonActivity** used for Fragment that not assigned to an Activity.

> Your project struct may not same as demo, so you probably have an different implements. However, demo project will be a reference.

> I use [Fragmentation](https://github.com/YoKeyword/Fragmentation) library in demo project. Thx the author.