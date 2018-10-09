## `users`
Necessary for basic functionality. Top priority.

column name       | data type | details
------------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`username`        | string    | not null, indexed, unique
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique
`email`           | string    | not null

* index on username, unique: true
* index on session_token, unique: true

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

column name        | data type | details
-------------------|-----------|-----------------------
`id`               | integer   | not null, primary key
`member_id`        | integer   | not null, indexed
`server_id`        | integer   | not null, indexed

* index on member_id
* index on server_id

belongs_to:
* member
* server
---

## `servers`
Necessary for basic functionality. Top priority.

column name       | data type | details
------------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`name`            | string    | not null
`owner_id`        | integer   | not null, indexed, unique

* index on owner_id, unique: true

has_many:
* memberships
* members, through memberships

---

## `categories`
Not strictly necessary. Second-order priority; may not implement. **NB:** If not implementing categories, channels should connect directly to servers!

column name        | data type | details
-------------------|-----------|-----------------------
`id`               | integer   | not null, primary key
`name`             | string    | not null
`server_id`        | integer   | not null, indexed, unique

* index on server_id, unique: true

belongs_to:
* server

has_many:
* channels

---

## `channels`
Necessary for basic functionality. Top priority.

column name        | data type | details
-------------------|-----------|-----------------------
`id`               | integer   | not null, primary key
`name`             | string    | not null
`category_id`      | integer   | not null, indexed, unique

* index on category_id, unique: true

belongs_to:
* category

has_many:
* messages

---

## `messages`
Necessary for basic functionality. Top priority.

column name        | data type | details
-------------------|-----------|-----------------------
`id`               | integer   | not null, primary key
`author_id`        | integer   | not null, indexed, unique
`channel_id`       | integer   | not null, indexed, unique
`content`          | string    | not null
`created_at`       | datetime  | not null
`updated_at`       | datetime  | not null

* index on author_id, unique: true
* index on channel_id, unique: true

belongs_to:
* author
* channel

has_many:
* reacts
* reactors, through reacts

---

## `reacts`
Not necessary. Third-order priority; to implement if time permits.

column name        | data type | details
-------------------|-----------|-----------------------
`id`               | integer   | not null, primary key
`user_id`          | integer   | not null, indexed
`message_id`       | integer   | not null, indexed
`emoji`            | string    | not null

* index on user_id
* index on message_id

belongs_to:
* user
* message

has_many:
* reacts
* reactors, through reacts

---

## `assignments`
Not necessary. Third-order priority; to implement if time permits.

column name        | data type | details
-------------------|-----------|-----------------------
`id`               | integer   | not null, primary key
`user_id`          | integer   | not null, indexed
`role_id`          | integer   | not null, indexed

* index on user_id
* index on role_id

belongs_to:
* user
* role

---

## `roles`
Not necessary. Third-order priority; to implement if time permits.

column name        | data type | details
-------------------|-----------|-----------------------
`id`               | integer   | not null, primary key
`server_id`        | integer   | not null, indexed, unique
`name`             | string    | not null

* index on server_id, unique: true

belongs_to:
* server

has_many:
* assignments
* assignees, through assignments

---

## `friendships`
Not necessary. Third-order priority; to implement if time permits.

column name        | data type | details
-------------------|-----------|-----------------------
`id`               | integer   | not null, primary key
`user_id`          | integer   | not null, indexed
`friend_id`        | integer   | not null, indexed

* index on user_id
* index on friend_id

belongs_to:
* user
* friend