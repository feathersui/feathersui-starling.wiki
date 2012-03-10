A basic example to get you started:

    // EMBEDDED_ATLAS_BITMAP, EMBEDDED_ATLAS_XML, and EMBEDDED_FONT_XML refer to files included with [Embed] metadata.
    var atlas:TextureAtlas = new TextureAtlas( Texture.fromBitmap( new EMBEDDED_ATLAS_BITMAP() ), XML( new EMBEDDED_FONT_XML() ) );
    var font:BitmapFont = new BitmapFont( atlas.getTexture( "font-texture-from-atlas" ), XML( new EMBEDDED_FONT_XML() ) );
    
    var button:Button = new Button();
    button.label = "Click Me";
    
    // styles and skins are set directly as properties
    button.verticalAlign = Button.VERTICAL_ALIGN_MIDDLE;
    button.horizontalAlign = Button.HORIZONTAL_ALIGN_CENTER;

    // BitmapFontTextFormat expands on the options available to BitmapFont
    // NaN for the font size means that the text should use the default size of the BitmapFont
    button.textFormat = new BitmapFontTextFormat(font, NaN, 0x343434);

    // the defaultSkin is used for any skin state that is missing (if upSkin, downSkin, etc. aren't defined).
    // in general, skins may be any Starling display object (not just images).
    button.defaultSkin = new Image( atlas.getTexture( "button-up-skin" ) );
    button.downSkin = new Image( atlas.getTexture( "button-down-skin" ) );
    
    // signals instead of events
    button.onRelease.add( function( button:Button ):void
    {
        trace( "clicked" );
    });
    
    this.addChild( button );

    // the button will auto-size based on the first skin it displays, after being added to the display list.
    // you may also set width and height manually, if you prefer.

    // if you ever need to force a redraw, call validate(). for instance, we might want to know what the
    // automatic values for width and height become, since we haven't set them ourselves.
    button.validate();
    trace( button.width, button.height ); // same as width and height of the defaultSkin texture