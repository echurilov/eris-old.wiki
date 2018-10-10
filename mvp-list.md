# MVP List
Eris, a Discord clone, is a chat application that allows users to join servers and send messages to each other in channels on those servers

## Planned Features

### 1. User registration and management (CRU, 1 day)
  * __Create:__ Users can sign up
  * __Read:__ User info is displayed on the page
  * __Update:__ Users can change their username and icon
  * Adequate styling
  * Smooth, bug-free navigation
  * Adequate and appropriate seeds to demonstrate the feature

### 2. Login/logout and session management (CD, 1 day)
  * __Create:__ Users can sign in
  * __Delete:__ Users can sign out
  * Users can use a demo login to try the site
  * Logged in users cannot reach registration page
  * Logged out users are redirected to registration page
  * Adequate styling
  * Smooth, bug-free navigation
  * Adequate and appropriate seeds to demonstrate the feature

### 3. Hosting on Heroku (.5 days)
  * Server online

### 4. Servers (CRUD, 2 days)
  * __Create:__ Users can create new servers
  * __Read:__ Users can view a list of servers of which they are a member
  * __Update:__ Users can rename and change the icon of servers they own
  * __Delete:__ Users can delete servers they own
  * Users must be logged in to view servers
  * Users can join existing servers
  * Adequate styling
  * Smooth, bug-free navigation
  * Adequate and appropriate seeds to demonstrate the feature

### 5. Channels (CRUD, 1 day)
  * __Create:__ Users can create channels
  * __Read:__ Users can view a list of channels in a server
  * __Update:__ Users can rename channels
  * __Delete:__ Users can delete channels
  * Adequate styling
  * Smooth, bug-free navigation
  * Adequate and appropriate seeds to demonstrate the feature

### 6. Live Chat (CRUD, 2 days)
  * __Create:__ Users can send messages
  * __Read:__ Users can view a log of messages in a channel
  * __Update:__ Users can edit messages
  * __Delete:__ Users can delete messages
  * Adequate styling
  * Smooth, bug-free navigation
  * Adequate and appropriate seeds to demonstrate the feature

### 7. Direct Messages (CRUD, 1 day)
  * __Create:__ Users can create private servers to direct message each other
  * __Read:__ Users can view a list of their DMs
  * __Update:__ Users can rename and change the icon of their DMs
  * __Delete:__ Users can delete their DMs
  * Users can view and send messages within DM servers
  * Adequate styling
  * Smooth, bug-free navigation
  * Adequate and appropriate seeds to demonstrate the feature

### 8. Production README (.5 days)
  * README posted

## Stretch Goals

### 9. Categories (CRUD, 1 day)
  * __Create:__ Users can create categories in servers
  * __Read:__ Channels are nested within categories
  * __Update:__ Users can rename categories
  * __Delete:__ Users can remove categories

### 10. Reacts (CRD, 1 day)
  * __Create:__ Users can react to messages with emoji
  * __Read:__ Users can see view reacts on messages
  * __Delete:__ Users can remove their reacts from messages

### 11. Friendships (CRD, 2 days)
  * __Create:__ Users can view a list of their friends
  * __Read:__ Users can add other users to their friend list
  * __Delete:__ Users can remove users from their friend list
  * Users can only send direct messages to their friends

### 12. Roles (CRUD, 3 days)
  * __Create:__ Users can create roles
  * __Read:__ Users are nested under roles in member list
  * __Update:__ Roles can be renamed
  * __Delete:__ Users can be removed from roles
  * Users can be assigned roles
  * Message CRUD is restricted by role
  * Channel CRUD is restricted by role
  * Category CRUD is restricted by role
  * React CRUD is restricted by role
  * Role CRUD is restricted by role

### 13. User Search (2 days)
  * Users can search for other users by username
  * Users can search for other users by email

### 14. Message Search (2 days)
  * Users can search for messages within a server by author
  * Users can search for messages within a server by content
  * Users can search for messages within a server by channel
