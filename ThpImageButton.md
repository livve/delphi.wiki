A button with an image and an optional caption, highlighting on mouse-over.

### Events

### Methods

- **procedure LoadFromFile(const AFileName: string)** Loads a glyph from a file.
- **procedure LoadFromJpegFile(const AFileName: string)** Loads a JPEG glyph from a file.

### Properties

- **Glyph: TPicture** Button's background glyph.
- **HighlightColor: TColor** Button's caption hover color.
- **ShadowColor: TColor** Button's caption shadow color.
- **TransparentGlyph: Boolean** When True the glyph is set to transparent.
- **UseShadowText: Boolean** When True the caption will be rendered with a shadow.