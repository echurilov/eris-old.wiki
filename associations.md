## `users`
Necessary for basic functionality. Top priority.

has_many:
* memberships
* servers, through memberships
* ownedServers
* messages
* reactions
* reactedMessages, through reactions
* assignments
* roles, through assignments

---

## `memberships`
Necessary for basic functionality. Top priority.

belongs_to:
* member
* server
---

## `servers`
Necessary for basic functionality. Top priority.

belongs_to:
* owner

has_many:
* memberships
* members, through memberships

---

## `categories`
Not strictly necessary. Second-order priority; may not implement. **NB:** If not implementing categories, channels should connect directly to servers!

belongs_to:
* server

has_many:
* channels

---

## `channels`
Necessary for basic functionality. Top priority.

belongs_to:
* category

has_many:
* messages

---

## `messages`
Necessary for basic functionality. Top priority.

belongs_to:
* author
* channel

has_many:
* reacts
* reactors, through reacts

---

## `reacts`
Not necessary. Third-order priority; to implement if time permits.

belongs_to:
* user
* message

has_many:
* reacts
* reactors, through reacts

---

## `assignments`
Not necessary. Third-order priority; to implement if time permits.

belongs_to:
* user
* role

---

## `roles`
Not necessary. Third-order priority; to implement if time permits.

belongs_to:
* server

has_many:
* assignments
* assignees, through assignments

---

## `friendships`
Not necessary. Third-order priority; to implement if time permits.

belongs_to:
* user
* friend
