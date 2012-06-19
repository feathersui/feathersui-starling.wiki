Don't consider this a comprehensive document on custom component development for Foxhole. That could probably easily fill a whole book. Instead, consider this an introduction to how the internals of Foxhole controls work. It's an evolving document that will probably be expanded in the future.

The best way to go beyond the topics below is to look at the actual source code for components like `Button`, `Slider` and others included with Foxhole. If you have any questions, the [Foxhole Q&A thread](http://forum.starling-framework.org/topic/official-foxhole-components-qa) on the Starling forum is a good place to ask. It's open to beginners and experts alike on any Foxhole topic, so don't worry about "cluttering it up" or anything like that.

# Component Lifecycle

To develop custom components for Foxhole, one should understand the basics of the Foxhole component lifecycle. A component goes through a number of distinct stages from creation to destruction.

* **Instantiation.** The component instance is created with the `new` keyword. It has not yet been added to the display list. Properties may be changed, and the new values will be saved, but the component will not react to those changes until after it has been added to the display list.

* **Initialization.** The component is added to the display list and its `initialize()` function is called. It will then validate for the first time, doing a complete redraw.

* **Validation.** The `draw()` function is called. The component should handle any changes that have been made to its properties. Then, if the component's dimensions have not be specified, it should automatically calculate ideal width and height values. These should be passed to `setSizeInternal()`. After the final dimensions are determined, the component should position and size its children.

* **Render.** The component validates immediately before rendering. Foxhole uses Starling's default rendering pipeline for display objects.

* **Invalidation.** Any time a property changes, the component should call `invalidate()` while passing in a flag to specify the type of invalidation. Examples of invalidation types include size, layout, and selection. Each component may have its own internal categorization of properties as invalidation flags, but a number of useful generic flags are defined on `FoxholeControl` as `protected` constants. After invalidation, the component will wait until the next render cycle to validate.

  The process of 1) invalidation, 2) validation, 3) rendering may repeat indefinitely until the end of the component's life.

* **Removal.** The component is removed from the display list. Unless it is added to the display list again, it will not validate. Property changes will be saved, but they will not be handled while the component is not attached to the stage.

* **Disposal.** Like all Starling display objects, Foxhole components have a `dispose()` function that may be used to do things like remove event listeners and dispose of children.

* **Garbage collection.** After all references to the component have been removed, it becomes eligible for garbage collection to be handled by the Flash runtime.

# Important Methods

The following functions are core parts of `FoxholeControl` and all component developers should be familiar with them.

Any code appearing within the **constructor** should be kept to a minimum. In general, most initialization code should appear within `initialize()` instead.

The `initialize()` method is called the first time that the component is added to the display list. It will only be called once in the component's lifetime. You may override this method to create children and handle other tasks that should be run when the component is first initialized.

The `invalidate()` method should be called to tell the component that a property has changed and that it needs to redraw itself. Typically, this method is called within a setter function. It takes one or more flags as arguments to inform the component what has changed. The component may use these flags to focus on redrawing only a subset of itself if some parts are able to remain the same.

The `draw()` method is called immediately before the component is rendered by Starling. You should override it to commit property changes, calculate an ideal size, and layout children.

The `isInvalid()` method is used to determine if a specific flag has been set with `invalidate()`. Call this in `draw()` to determine which parts of the component need to be redrawn.

The `setSizeInternal()` method is called to specify ideal dimensions. It chooses between explicit and ideal dimensions to calculate the final "actual" dimensions used for layout. The final argument determines if the component should invalidate after adjusting the dimensions. If you call it during validation (during `draw()`, basically), then you should probably pass `false`. Otherwise, the component will end up redrawing itself every render cycle, which you probably don't want. See the section below for more detailed information on component sizing.

## Component Dimensions

`FoxholeControl` provides a number of useful width and height values. Understanding the difference between them is important.

The `width` and `height` getters and setters expose the component's dimensions externally. The values returned by the getters are determined based on a number of factors. They may be explicit dimensions passed to the setters or they may be ideal dimensions calculated automatically because no explicit dimensions were specified.

The `explicitWidth` and `explicitHeight` variables are changed if the `width` and `height` setters are called with numeric values. In the following example, a `Button` control is created, and its `width` property is set to `150` pixels. Internally, the button will store this value in the `explicitWidth` variable.

    var button:Button = new Button();
    button.width = 150;

The `actualWidth` and `actualHeight` variables are the values returned by the `width` and `height` getters. These values should also be used when drawing the component. The "actual" dimensions typically default to the values of `explicitWidth` and `explicitHeight`, but if explicit dimensions are not specified, the component may try to calculate ideal dimensions. These could be hard-coded pixel values or they could be determined based on the dimensions of skins or other children (such as sub-components). How the ideal dimensions are calculated is often different from component to component.

A custom component should pass its ideal calculated dimensions to the `setSizeInternal()` method before the layout phase. This method will determine if the dimensions were already set explicitly. If so, the ideal values will be ignored, and the `actualWidth` and `actualHeight` variables will be set to the explicit dimensions. If not, they will be set to the ideal dimensions instead.

If explicit dimensions have been set, and you want to use the component's ideal dimensions instead, pass `NaN` to the `width` and `height` setters.

The `minWidth` and `minHeight` properties are used by `setSizeInternal()` to adjust the ideal dimensions to a minimum value. `minWidth` and `minHeight` do _not_ affect explicit dimensions in any way.

# Best Practices

`FoxholeControl` provides a single, simple `draw()` function for validation. In general, though, a little extra structure can go a long way to help organize your components validation code. The core components in Foxhole typically break up validation into three phases. If you're familiar with Apache Flex, you should recognize them.

The first phase passes properties to children. If a property change requires creating or destroying a child dynamically (such as item renderers in a list), it should happen here.

The second phase calculates the ideal dimensions of the component. In general, all children should be created by now, and they may need to be validated so that their own dimensions are known in case they affect the dimensions of their parent.

The third phase is for layout. Children are positioned and resized, using the `actualWidth` and `actualHeight` properties as the final dimensions of the component.

These three phases are not a core part of `FoxholeControl`. They are not required, but they provide a useful structure for organizing validation code.

# Helpful Properties

The `isQuickHitAreaEnabled` property is similar to `mouseChildren` from the classic display list. However, it takes things a step further and limits the component's hit area to a simple rectangle, which can improve performance of touch hit tests. The rectangular hit area is automatically calculated based on the component's "actual" dimensions. This is most useful in buttons, but any component where the children don't need to receive touch events can benefit from it.

For more tutorials, return to the [Foxhole for Starling Wiki](./).