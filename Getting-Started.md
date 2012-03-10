A basic example to get you started:

    // EMBEDDED_ATLAS_BITMAP, EMBEDDED_ATLAS_XML, and EMBEDDED_FONT_XML refer to files included with [Embed] metadata.
    var atlas:TextureAtlas = new TextureAtlas( Texture.fromBitmap( new EMBEDDED_ATLAS_BITMAP() ), XML( new EMBEDDED_FONT_XML() ) );
    var font:BitmapFont = new BitmapFont( atlas.getTexture( "font-texture-from-atlas" ), XML( new EMBEDDED_FONT_XML() ) );
    
    var button:Button = new Button();
    button.label = "Click Me";
    
    // styles are set directly on the controls. No setStyle() and getStyle() calls.
    // BitmapFontTextFormat expands on the options available to BitmapFont
    // NaN for the font size means that the text should use the default size of the BitmapFont
    button.textFormat = new BitmapFontTextFormat(font, NaN, 0x343434);
    // the defaultSkin is used for any skin state that is missing (if upSkin, downSkin, etc. aren't defined).
    button.defaultSkin = new Image( atlas.getTexture( "button-up-skin" ) );
    button.downSkin = new Image( atlas.getTexture( "button-down-skin" ) );
    
    // signals instead of events
    button.onRelease.add( function( button:Button ):void
    {
        trace( "clicked" );
    });
    
    this.addChild( button );
    // the button will auto-size based on the first skin it displays
    // you may also set width and height manually
    
    
    
    
    