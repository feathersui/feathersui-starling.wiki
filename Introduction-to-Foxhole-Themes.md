A theme in Foxhole is an object that watches the display list for when new children are added, and it automatically applies skins to Foxhole components based on some simple rules. Themes make it easy to put all of your code for component skinning in one place instead of mixed in everywhere (and possibly duplicated) throughout your app or game's code. A number of sample themes are available from the [foxhole-starling-examples](https://github.com/joshtynjala/foxhole-starling-examples) project.

# Initializing a Theme

In the following example, we'll use the example [MinimalTheme](https://github.com/joshtynjala/foxhole-starling-examples/tree/master/MinimalTheme).

In your project's root Starling display object, add an `Event.ADDED_TO_STAGE` listener in the constructor.

	public function Main()
	{
		this.addEventListener( Event.ADDED_TO_STAGE, addedToStageHandler );
	}

	private function addedToStageHandler( event:Event ):void
	{
		// more here later
	}

Next, let's add a member variable for the theme:

	private var theme:MinimalTheme;

Now, inside `addedToStageHandler()`, the first thing we should do is instantiate the theme. This needs to be done before we add any component's to our app:

	this.theme = new MinimalTheme( this.stage );

We pass in a display object. This should be the highest level of our application's display list. It's where we will to watch for new components being added. Generally, this should be the Starling stage.

To test it out, let's create a button (on the next line, after we've created the theme):

	var button:Button = new Button();
	button.label = "Click Me";
	button.x = 200;
	button.y = 150;
	this.addChild( button );

That's it! The theme was ready to go before we added the button, and anything else that we add to the display list after this will be skinned too.

Most of the [Foxhole example apps](https://github.com/joshtynjala/foxhole-starling-examples) use themes. Take a look at the source code for these projects to see how they initialize their themes in the context of a larger app.

## File Size Warning

The example themes generally skin every available component in Foxhole. This means that all Foxhole components will be compiled into your application, including the ones that you don't actually use. To save on file size, you should consider removing references to all components that you are not using from your app's local copy of the theme.

Obviously, if you create a [custom theme](Creating-a-Custom-Foxhole-Theme) for your application or game, you will probably skin only the components that you plan to use in your UI. In this case, the file size will not be affected by extra, unused components.

## Related Links

* [Creating a Custom Foxhole Theme](Creating-a-Custom-Foxhole-Theme)

For more tutorials, return to the [Foxhole for Starling Wiki](./).