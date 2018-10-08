# HTML

## `GET /` `StaticPagesController#root`

# API Endpoints

## `users`
* `POST /api/users` sign up

## `session`
* `POST /api/session` login
* `DELETE /api/session` logout

## `servers`
* `GET /api/servers` server index
* `POST /api/servers` create server
* `DELETE /api/:server` delete server

## `channels`
* `GET /api/:server/channels` channel index
* `POST /api/:server/channels` create channel
* `PATCH /api/:server/:channel` edit channel
* `DELETE /api/:server/:channel` delete channel

## `messages`
(research websocket! backend route for messages may work differently with it!)
* `GET /api/:server/:channel/messages` messages index
* `POST /api/:server/:channel/messages` create message
* `GET /api/:server/:channel/:message` show message
* `PATCH /api/:server/:channel/:message` edit message
* `DELETE /api/:server/:channel/:message` delete message

## `reacts` (stretchgoal)
* `POST /api/:server/:channel/:message/reacts` add react
* `DELETE /api/:server/:channel/:message/:reacts` remove react