Custom panel component implementing a tab strip. A custom glyph can be used for the tab painting.

### Events

- **OnTabChanged: ThpTabChangedEvent**

### Methods

- **procedure AddTab(const ATitle, AHint: string);**
- **procedure DeleteTab(AIndex: Integer);**
- **procedure LoadFromFile(const AFileName: string);**
- **procedure RenameTab(AIndex: Integer; const ATitle: string);**

### Properties

- **Glyph: TPicture**
- **HighlightColor: TColor**