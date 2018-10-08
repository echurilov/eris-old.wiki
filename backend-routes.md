## users
* POST /api/users - sign up

## session
* POST /session - login
* DELETE /session - logout

## servers
* GET /servers - server index
* POST /servers - create server
* DELETE /:server - delete server

## channels
* GET /:server/channels - channel index
* POST /:server/channels - create channel
* PATCH /:server/:channel - edit channel
* DELETE /:server/:channel - delete channel

## messages
* GET /:server/:channel/messages - messages index
* POST /:server/:channel/messages - create message
* PATCH /:server/:channel/:message - edit message
* DELETE /:server/:channel/:message - delete message
(research websocket! backend route for messages may work differently with it!)