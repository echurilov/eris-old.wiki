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

---

## `memberships`
Necessary for basic functionality. Top priority.

column name        | data type | details
-------------------|-----------|-----------------------
`id`               | integer   | not null, primary key
`member`           | integer   | not null, indexed
`server`           | integer   | not null, indexed

* index on member
* index on server

---

## `servers`
Necessary for basic functionality. Top priority.

column name       | data type | details
------------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`name`            | string    | not null
`owner`           | integer   | not null, indexed, unique
`email`           | string    | not null

* index on owner, unique: true

---

## `categories`
Not strictly necessary. Second-order priority; may not implement. **NB:** If not implementing categories, channels should connect directly to servers!

column name        | data type | details
-------------------|-----------|-----------------------
`id`               | integer   | not null, primary key
`name`             | string    | not null
`server`           | integer   | not null, indexed, unique

* index on server, unique: true

---

## `channels`
Necessary for basic functionality. Top priority.

column name        | data type | details
-------------------|-----------|-----------------------
`id`               | integer   | not null, primary key
`name`             | string    | not null
`category`         | integer   | not null, indexed, unique

* index on category, unique: true

---

## `messages`
Necessary for basic functionality. Top priority.

column name        | data type | details
-------------------|-----------|-----------------------
`id`               | integer   | not null, primary key
`author`           | integer   | not null, indexed, unique
`channel`          | integer   | not null, indexed, unique
`content`          | string    | not null
`timestamp`        | integer   | not null

* index on author, unique: true
* index on channel, unique: true

---

## `reacts`
Not necessary. Third-order priority; to implement if time permits.

column name        | data type | details
-------------------|-----------|-----------------------
`id`               | integer   | not null, primary key
`user`             | integer   | not null, indexed
`message`          | integer   | not null, indexed
`emoji`            | string    | not null

* index on user
* index on message

---

## `assignments`
Not necessary. Third-order priority; to implement if time permits.

column name        | data type | details
-------------------|-----------|-----------------------
`id`               | integer   | not null, primary key
`user`             | integer   | not null, indexed
`role`             | integer   | not null, indexed

* index on user

---

## `roles`
Not necessary. Third-order priority; to implement if time permits.

column name        | data type | details
-------------------|-----------|-----------------------
`id`               | integer   | not null, primary key
`server`           | integer   | not null, indexed, unique
`name`             | string    | not null

* index on server, unique: true

---

## `friendships`
Not necessary. Third-order priority; to implement if time permits.

column name        | data type | details
-------------------|-----------|-----------------------
`id`               | integer   | not null, primary key
`user`             | integer   | not null, indexed
`friend`           | integer   | not null, indexed

* index on user
* index on friend
