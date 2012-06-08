Themes in Foxhole are classes that watch the display list for new children and automatically apply skins to Foxhole components.

The official examples themes extend a class named `AddedWatcher`. An `AddedWatcher` listens for `Event.ADDED` on the display list. This is a bubbling event, so the `AddedWatcher` knows when absolutely anything is added to the display list. When it encounters a Foxhole component datatype that it recognizes (such as `Button`, `Slider` or `ToggleSwitch`) and the instance matches some other identifying parameters (explained below), it applies the appropriate skin to the component.

A good way to understand how the theming works is to think of it as being a bit like simplified CSS selectors.

When you create an `AddedWatcher`, you add an "initializer" function for each type. This is sort of like targeting a `div`, `span`, or another element in HTML.

Inside the initializer function, you can check the `nameList` of the component instance for a specific name. For instance, the thumb on a `ToggleSwitch` has a name `"foxhole-toggle-switch-thumb".` Names work kind of like CSS classes. A single instance can have many "names" and many instances may share a particular name.

So, if Foxhole themes had a CSS-like dialect, we might create a declaration like this:

    Button.foxhole-toggle-switch-thumb {}

Since we're using ActionScript, we add an initializer function for the `Button` class, and inside, we check for the `"foxhole-toggle-switch-thumb"` name, like this:

    addedWatcher.addInitializer(Button, buttonInitializer);
    
    function buttonInitializer(button:Button):void
    {
        if(button.nameList.contains("foxhole-toggle-switch-thumb"))
        {
            //found it
        }
    }

An initializer function might check against many different possible names for buttons. Usually, names are declared for subcomponents (such as the `ToggleSwitch` or `Slider` thumbs) or you might create names specifically for a game or application that you are developing. For instance, you might want to display some buttons a realistic skeuomorphic style and others in a more simplified flat style.

Some example themes are available as part of the [foxhole-starling-examples](https://github.com/joshtynjala/foxhole-starling-examples) project.