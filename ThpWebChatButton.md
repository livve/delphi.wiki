A graphic control component acting as two buttons. Takes a glyph representing three states: web selected, web selected with chat notification and chat selected.

### Events

- **OnButtonChanged: TNotifyEvent** Triggered when the button changes state.

### Methods

- **procedure LoadFromFile(const AFileName: string)** Loads a glyph from a file.
- **procedure LoadFromJpegFile(const AFileName: string)** Loads a JPEG glyph from a file.

### Properties

- **Glyph: TPicture** Glyph to use for display.
- **Notify: Boolean** When true the third glyph is shown to indicate a notification.
- **ToggleState: ThpWebChatState** State of the button, web or chat.