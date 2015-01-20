Memo component with additional top and bottom scroll events, methods and properties.

### Events

- **OnBottom (TNotifyEvent)** Triggered when the scroll position reaches the bottom position.
- **OnEndScroll (TNotifyEvent)** Triggered when the scrolling is stopped.
- **OnTop (TNotifyEvent)** Triggered when the scroll position reaches the top position.

### Methods

- **procedure ToBottom;** Move the scroll position to the bottom.
- **procedure ToTop;** Move the scroll position to the top.

### Properties

- **IsAtBottom (Boolean)** Returns true when the scroll position is at the bottom position.
- **IsAtTop (Boolean)** Returns true when the scroll position is at the top position.