# Components
## Root 
## App
### Header
### Left Sidebar
### Right Sidebar
### Main
### Footer

# Routes
## /
### splash
## /login
### SessionForm
## /signup
### SessionForm
## /:userId
### FriendIndex
landing page after login/signup
will just display all users until friendship is implemented
## /servers
### ServerIndex
index of servers user is a member of (left sidebar)
## /server
### ServerShow
info on server being viewed (left sidebar header)
## :serverId/channels
###ChannelIndex
index of channels on the server being viewed (left sidebar)
## :serverId/:channelId
###ChannelShow
info on the channel being viewed (main header)
## /:serverId/search
### SearchForm
search for posts by user, channel, content (right sidebar header)
## /users
###UserIndex
index of users in channel (right sidebar)
## :serverId/:channelId/messages
###MessageIndex
index of messages in channel being viewed (main)
###MessageShow
individual message (displays username, avatar, timestamp, content, edit/delete buttons)
## :serverId/:channelId/:messageId
## :serverId/:channelId/messages/new
###MessageForm
message posting interface (footer)
## :serverId/:channelId/:messageId/edit
###MessageEditForm
message editing interface (inline main)
