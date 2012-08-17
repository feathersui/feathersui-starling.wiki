A few tips for common issues you may encounter as a new Foxhole for Starling user.

## Why do I get null object reference runtime errors the first time I try to display a Foxhole component?

Have you instantiated a theme? If not, have you provided your own skins? The Foxhole components don't have default skins. Default skins would add unneeded extra filesize to your projects. On mobile, every byte counts, especially since AIR's captive runtime is so huge. Take a look at some of the example themes in the [foxhole-starling-examples](https://github.com/joshtynjala/foxhole-starling-examples) project.

## When I test in FlashDevelop or IntelliJ with one of the example themes, why do the Foxhole components appear very small?

The Foxhole themes that are included as examples scale based on DPI to ensure that the components and text display at the same physical size (as in inches or centimeters) on different screens. Unlike Flash Builder, other IDEs don't seem to inform ADL (AIR Debug Launcher) that a specific device needs a custom DPI value to be simulated properly.

To get everything to scale correctly, add `-XscreenDPI [dpi]` to ADL's command line arguments (your IDE should expose a field for this somewhere). Pass in the appropriate DPI for the device that you want to simulate. For example, to simulate an iPhone with a Retina display, you would use `-XscreenDPI 326`. The Wikipedia article [List of displays by pixel density](http://en.wikipedia.org/wiki/List_of_displays_by_pixel_density) provides a useful list of DPI values (and screen resolutions) for many different devices that you might want to simulate.

## When I try to access the `width` or `height` of a Foxhole component, why do I get `0`?

Foxhole components use a system of invalidation to delay expensive redraws a bit so that you can change multiple properties at a time. If you haven't set the `width` and `height` explicitly, they will automatically resize themselves to a set of "ideal" dimensions. However, this doesn't happen until they validate/redraw. You can short-circuit the delay on validation, and make it happen immediately, by calling the `validate()` function yourself.

	label.text = "hello";
	trace( label.width );	// 0
	label.validate();		//draw yourself, now!
	trace( label.width );	// 150 (or an appropriate value for the font you chose)

Please note that the component must be on the display list for `validate()` to work. A call to `validate()` does nothing if the component doesn't have access to the stage.

To more information about Foxhole, return to the [Foxhole for Starling Wiki](./).