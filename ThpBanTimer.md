A timer component for managing/storing banned users.

### Events

No public events.

### Methods

- **procedure Add(const AItem: string; ADate: TDateTime);** Add a new item to the list with a release date.
- **function IsBanned(const AItem: string): Boolean;** Check if a specific item is in the list.
- **procedure ClearItem(const AItem: string);** Remove a specific item from the list.
- **procedure LoadFromFile(const AFileName: string);** Load items from a file.
- **procedure SaveToFile(const AFileName: string);** Save items to a file.
- **procedure LoadFromStream(AStream: TStream);** Load items from a stream.
- **procedure SaveToStream(AStream: TStream);** Save items to a stream.

### Properties

No public properties.