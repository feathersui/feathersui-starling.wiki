A theme in Foxhole is an object that watches the display list for when new children are added, and it automatically applies skins to Foxhole components based on some simple rules. Themes make it easy to put all of your code for component skinning in one place instead of mixed in everywhere (and possibly duplicated) in your app or game's code. A number of sample themes are available from the [foxhole-starling-examples](https://github.com/joshtynjala/foxhole-starling-examples) project.

**Note:** This document is currently incomplete.

## File Size Warning

The example themes generally skin every available component in Foxhole. This means that all Foxhole components will be compiled into your application, including the ones that you don't actually use. To save on file size, you should consider removing references to all components that you are not using from your app's local copy of the theme.

Obviously, if you create a [custom theme](Creating-a-Custom-Foxhole-Theme) for your application or game, you will probably skin only the components that you plan to use in your UI. In this case, the file size will not be affected by extra, unused components.

## Related Links

* [Creating a Custom Foxhole Theme](Creating-a-Custom-Foxhole-Theme)

For more tutorials, return to the [Foxhole for Starling Wiki](./).