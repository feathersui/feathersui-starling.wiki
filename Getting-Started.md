In the following example, we'll create a Foxhole Button control. This is a very simple demonstration that sets a label, adds an event listener, and applies a few styles and skins. In a full application or game, the skinning would probably be handled with a theme class instead, to avoid duplicate code. When you're done reading everything here, be sure to take a look at the themes included with the [Foxhole for Starling Examples](https://github.com/joshtynjala/foxhole-starling-examples) to learn how more advanced skinning works.

First, let's create a couple of things we'll need from Starling. We need a texture atlas for the button's skins and the font image. We also need a BitmapFont. 

    var atlas:TextureAtlas = new TextureAtlas( Texture.fromBitmap( new EMBEDDED_ATLAS_BITMAP() ), XML( new EMBEDDED_ATLAS_XML() ) );
    
    var font:BitmapFont = new BitmapFont( atlas.getTexture( "font-texture-from-atlas" ), XML( new EMBEDDED_FONT_XML() ) );

The constants `EMBEDDED_ATLAS_BITMAP`, `EMBEDDED_ATLAS_XML`, and `EMBEDDED_FONT_XML` refer to files included with `[Embed]` metadata, like this:

    [Embed(source="pathToAtlasImage.png")]
    private static const EMBEDDED_ATLAS_BITMAP:Class;
    
    [Embed(source="pathToAtlasXml.xml",mimeType="application/octet-stream")]
    private static const EMBEDDED_ATLAS_XML:Class;
    
    [Embed(source="pathToFntFile.fnt",mimeType="application/octet-stream")]
    private static const EMBEDDED_FONT_XML:Class;

The Atlas bitmap and XML files come from a _texture atlas_ generator, such as [TexturePacker](http://www.texturepacker.com/). The FNT file comes from a bitmap font generator, like [BMFont](http://www.angelcode.com/products/bmfont/) for Windows or [Glyph Designer](http://glyphdesigner.71squared.com/) on Mac OS X. In this case, we're assuming that the image generated for the bitmap font is included in the texture atlas too.

Next, create the button and set it's label:

    var button:Button = new Button();
    button.label = "Click Me";
    
Foxhole's styling system is nice and basic. No calls to `getStyle()` and `setStyle()`. Instead, all styles and skins are properties on the control.

    button.verticalAlign = Button.VERTICAL_ALIGN_MIDDLE;
    button.horizontalAlign = Button.HORIZONTAL_ALIGN_CENTER;

The `verticalAlign` and `horizontalAlign` properties refer to the button's content (the label and optional icon). If you use an icon skin, you can also set the icon's position, but we'll skip that in this example.

The `BitmapFontTextFormat` class expands and overrides the options available to `BitmapFont` from Starling. You can override the font size and color, for instance. It isn't shown here, but you can also modify the letter spacing.

    button.defaultTextFormat = new BitmapFontTextFormat(font, NaN, 0x343434);

When we set the size to `NaN`, the button's label will use the default size from the `BitmapFont`.

Now, let's set some skins for various button states.

    button.defaultSkin = new Image( atlas.getTexture( "button-up-skin" ) );
    button.downSkin = new Image( atlas.getTexture( "button-down-skin" ) );

The `defaultSkin` property is used when any specific skin state is missing. In other words, if we don't define `upSkin`, then the button will try to use `defaultSkin` instead. This can be useful if multiple states use the same skin. In general, skins may be any Starling display object (not just images).
    
To know when the button has been tapped or clicked, we listen to the `onRelease` signal. There is also an `onPress` signal to know when the button is touched and in a down state.

    button.onRelease.add( function( button:Button ):void
    {
        trace( "tapped!" );
    });
    
Foxhole controls are regular Starling display objects.

    this.addChild( button );

Notice that we didn't set dimensions of the button. The button will auto-size based on the first skin it displays, after we add it to the display list. You may also set the `width` and `height` properties manually, if you prefer.

If you ever need to force a redraw of any Foxhole control, call `validate()`. For instance, since we're letting the button auto-size, we might want to know what `button.width` and `button.height` get changed to.

    button.validate();
    trace( button.width, button.height ); // same as width and height of the defaultSkin texture

That should get you started with the basics of working with Foxhole for Starling components. For more extensive sample code and themes, check out the [Foxhole for Starling Examples](https://github.com/joshtynjala/foxhole-starling-examples). For more tutorials, return to the [Foxhole for Starling Wiki](./).