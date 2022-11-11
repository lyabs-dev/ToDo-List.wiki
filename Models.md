# To-Do List models

## User
_UserItem - UserRepository - UserProvider_

### Item
* `- authId `(string)`
* `- document `(DocumentSnapshot) [Not Saved]` 
* `- Email `(string)`
* `- name `(string)`

* `+ fromMap
* `+ toMap

### Provider - Repository
* `+ add
* `+ update
* `+ get
* `+ getFromEmail
* `+ getCurrentUser `[with shared preferences]`
* `+ setCurrentUser `[with shared preferences]`

## Note
_NoteItem - NoteRepository - NoteProvider_

### Item
* `- document `(DocumentSnapshot) [Not Saved]`
* `- userId `(string)`
* `- title `(string)`
* `- description `(string)`
* `- dateTime `(DateTime)`
* `- remind `(bool)`
* `- creationDate `(string)`

* `+ toMap
* `+ fromMap

### Provider - Repository
* `+ add
* `+ update
* `+ delete
* `+ get
* `+ getUserNotes