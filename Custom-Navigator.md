For general purpose, Rabbits’ DefaultNavigator only support navigations to Activity Components. If you’re using Fragment, you need to implement custom navigator. Dome project gives you an example.

To implement a custom navigator, extends DefaultNavigator so it cover Activity part automatically and override `handleStart` and `obtain` method.

My suggestion is having a look at the demo project.