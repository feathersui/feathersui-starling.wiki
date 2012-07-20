Let's learn a bit about how Foxhole themes work. You may want to download one of the example themes that are available as part of the [foxhole-starling-examples](https://github.com/joshtynjala/foxhole-starling-examples) to see the code for a theme.

The official examples themes extend a class named `AddedWatcher`. An `AddedWatcher` listens for `Event.ADDED` on the display list. This is a bubbling event, so the `AddedWatcher` knows when absolutely anything is added to the display list. When it encounters a Foxhole component datatype that it recognizes (such as `Button`, `Slider` or `ToggleSwitch`), the theme applies an appropriate skin to the component.

A good way to understand how the theming works is to think of it as being a bit like simplified CSS selectors. If Foxhole themes had a CSS-like dialect, we might create a declaration like this to skin the thumb on a `ToggleSwitch` component:

    Button.foxhole-toggle-switch-thumb {}

We don't actually have declarative selectors in Foxhole at the moment, but we can do something similar in ActionScript. First, we  we want to add an "initializer" function for the `Button` class. This is like targeting an HTML element type like `div` or `span`. Inside, we can check the component instance for specific "names" that indentify different types of buttons. The name list is like a list of CSS classes. A component can have many names, and many components can share the same name. Here, we check for the name `"foxhole-toggle-switch-thumb"`:

    addedWatcher.addInitializer(Button, buttonInitializer);
    
    function buttonInitializer(button:Button):void
    {
        if(button.nameList.contains("foxhole-toggle-switch-thumb"))
        {
            //add your skins to the toggle switch thumb here
        }
    }

An initializer function can check for many different possible names for buttons. Usually, names are declared for subcomponents (such as the `ToggleSwitch` or `Slider` thumbs) or you might create names specifically for a game or application that you are developing. For instance, you might want to display some buttons with a realistic 3Dish style and others in a more simplified flat style. Or maybe you want back buttons to have an arrow-like shape to literally point back to the previous menu in your app. Simply add different names to each style of button to ensure that your theme will apply different skins to each.

For more tutorials, return to the [Foxhole for Starling Wiki](./).