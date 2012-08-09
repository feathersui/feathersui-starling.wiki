In the following beginner-level tutorial, we'll create our first Foxhole Button control. This is a very simple demonstration that sets a label, adds an event listener, and applies a skin.

## Prerequisites
* You should understand how to set up a regular Starling project. Please start with the [Starling guides and tutorials](http://gamua.com/starling/help/), if you're new to Starling.
* You should download the [Hello World example](https://github.com/joshtynjala/foxhole-starling-examples/tree/master/HelloWorld) for the complete source code and assets used below.

## Final Result
![Screenshot of the Foxhole for Starling Hello World example](http://flashtoolbox.com/foxhole-starling/showcase/images/foxhole-hello-world-example.jpg)

See the [Hello World example](http://flashtoolbox.com/foxhole-starling/examples/hello-world/) in your browser.

## Walkthrough

The following class should be the root display object that is initialized with Starling. Here's the basic structure of the class that we'll start with. Most of the code we add later will go into the `addedToStageHandler()`.

	public class Main extends Sprite
	{
		public function Main()
		{
			this.addEventListener(Event.ADDED_TO_STAGE, addedToStageHandler);
		}
		
		protected var button:Button;
		protected var atlas:TextureAtlas;
		protected var font:BitmapFont;
		
		protected function addedToStageHandler(event:Event):void
		{
		}
	}

Let's start by embedding a few important assets for our skinning. These embeds should be added above the constructor.

	[Embed(source="/../assets/images/atlas.xml",mimeType="application/octet-stream")]
	public static const ATLAS_XML:Class;
	
	[Embed(source="/../assets/images/atlas.png")]
	public static const ATLAS_IMAGE:Class;
	
	[Embed(source="/../assets/images/tahoma30.fnt",mimeType="application/octet-stream")]
	public static const FONT_XML:Class;

Texture atlases are essential to getting the best performance in Starling, so our button's skins and bitmap font are combined into a single texture atlas. These files are included with the source code for the Hello World project. The atlas PNG and XML files were created by [TexturePacker](http://www.texturepacker.com/). The FNT file (and the associated image that was included in the atlas) comes from [BMFont](http://www.angelcode.com/products/bmfont/).

In `addedToStageHandler()` Let's initialize our `TextureAtlas` and `BitmapFont` instances using the embedded assets:

	this.atlas = new TextureAtlas( Texture.fromBitmap( new ATLAS_IMAGE(), false ), XML( new ATLAS_XML() ) );
	this.font = new BitmapFont( this.atlas.getTexture( "tahoma30_0" ), XML( new FONT_XML() ) );

Notice that the texture passed to the `BitmapFont` constructor comes from the texture atlas.

Now, all of our assets are loaded and ready to use. Let's create the button and set it's label:

	this.button = new Button();
	this.button.label = "Click Me";
	this.addChild( button );

Our button isn't ready yet, though. It has no skin. If you were to run the example now, it would either show nothing or it might throw a runtime error about a null object reference. Let's start by setting it's "default" skin.
    
	this.button.defaultSkin = new Image( this.atlas.getTexture("button-up-skin") );

Buttons can have many states depending on things like whether they are being hovered over, pressed, and if they are selected or disabled. If you do not have a skin defined for a specific state, the button will fall back to its default skin. In general, it's best to use the skin meant for the button's **up** state as the default skin.

We'll also provide a down skin:

	this.button.downSkin = new Image(this.atlas.getTexture("button-down-skin"));

Next, we need to pass our font to the button for its label. Like with skins, the text format can be different for every button state too. In this case, we'll just provide a default text format that will be shared across all states.

	this.button.defaultLabelProperties.textFormat = new BitmapFontTextFormat(this.font, 30, 0x000000);

If we want to do something when the button is tapped or clicked, we should listen to the `onRelease` signal. Foxhole uses [as3-signals](https://github.com/robertpenner/as3-signals/) instead of events. They're pretty cool.

	this.button.onRelease.add( button_onRelease );

Our listener function should look something like this:

	protected function button_onRelease(button:Button):void
	{
	}

For brevity, I've omitted the code in the `button_onRelease()` function that switches the button's label between different values. It is included in the full source code.

Finally, let's position the button in the middle of the stage. First, though, let's take note of one thing about how Foxhole controls work. Foxhole uses a system of invalidation that delays redraws until just before the next render pass from Starling. This keeps Foxhole from using too much CPU by redrawing over and over again when you need to change multiple properties all at once.

At this moment, our button still has `width` and `height` values of `0` because it hasn't drawn yet. Foxhole controls automatically resize themselves to an "ideal" size when they redraw (unless you explicitly set your own width and height values). We want to position our button immediately, though. To make a Foxhole control draw *right now*, call `validate()`:

	this.button.validate();

Now, we can position our button correctly because it will report appropriate dimensions based on the size of the skin and the size of the label:

	this.button.x = (this.stage.stageWidth - this.button.width) / 2;
	this.button.y = (this.stage.stageHeight - this.button.height) / 2;

## Conclusion

That should get you started with the very basics of working with Foxhole for Starling components. For more extensive sample code and themes, check out the [Foxhole for Starling Examples](https://github.com/joshtynjala/foxhole-starling-examples). For more tutorials, return to the [Foxhole for Starling Wiki](./).