Custom panel component implementing a tab strip. A custom glyph can be used for the tab painting.

### Events

- **OnTabChanged: ThpTabChangedEvent**

### Methods

- **procedure AddTab(const ATitle, AHint: string);**
- **procedure DeleteTab(AIndex: Integer);**
- **procedure LoadFromFile(const AFileName: string);**
- **procedure LoadFromJpegFile(const AFileName: string)** Loads a JPEG glyph from a file.
- **procedure RenameTab(AIndex: Integer; const ATitle: string);**

### Properties

- **Glyph: TPicture**
- **HighlightColor: TColor**