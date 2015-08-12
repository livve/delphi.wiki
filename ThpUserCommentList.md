User comment list.

### Methods

- **procedure AddOrUpdate(const AUser, AComment: string);** Add or update a user's comment.
- **procedure Clear;** Clear the list.
- **procedure Delete(const AUser: string);** Delete a user from the list.
- **function Find(const AUser: string): ThpComment;** Find a user.
- **function GetComment(const AUser: string): string;** Get a user's comment.
- **function GetDataString: string;** Get the list as a single formatted string.
- **procedure LoadFromString(AData: string);** Import a list from a formatted string.
