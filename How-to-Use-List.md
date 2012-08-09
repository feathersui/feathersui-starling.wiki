The [`List`](http://flashtoolbox.com/foxhole-starling/documentation/org/josht/starling/foxhole/controls/List.html) class renders a series of items from a flat data source such as an `Array` or `Vector`. It includes support for selection, scrolling, custom layouts, and custom item renderers.

# Setting a Data Provider

# Item Renderers

## Skinning Item Renderers Without a Theme

If you want to skin a list's item renderers, but you aren't using a theme, you can take advantage of the `itemRendererFactory` property on the `List` class. By default, lists simply instantiate the class specified with the `itemRendererType` property, but you can pass a function to the `itemRendererFactory` property. The factory will create an `IListItemRenderer` instance, and it has the opportunity to set properties, including skins.

In the example below, an `itemRendererFactory` creates a `DefaultListItemRenderer` with a skin a text format.

	list.itemRendererFactory = function():IListItemRenderer
	{
		var renderer:DefaultListItemRenderer = new DefaultListItemRenderer();
		renderer.defaultSkin = new Image(texture);
		renderer.defaultLabelProperties.textFormat = new BitmapFontTextFormat(font);
		return renderer;
	}

# Performance Tips

## Virtual Layouts

## `DefaultItemRenderer` Optimization

# Advanced Topics

## Data Descriptors