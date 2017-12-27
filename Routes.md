## Frontend Routes
* `/login`
* `/signup`
* `/messages/:channelID`
* `/messages/channel/new`
* `/messages/:directmessageID`
* `/messages/directmessage/new`

***


## API EndPoints

* ### Users
  * `GET /api/users` - returns the user information for users in the channel/dm
  * `POST /api/users` - sign up
* ### Channels
  * `GET /api/messages/channels` - returns all channels user is subscribed to
  * `GET /api/messages/channels/:id` - returns channel
  * `POST /api/messages/channels` - creates a channel
  * `PATCH /api/messages/channels/:id` - edits a channel, if owner
  * `DELETE /api/messages/channels/:id` - deletes channel, if owner
* ### DirectMessages
  * `GET /api/messages/directmessage` - returns all direct messages user is subscribed to
  * Same routes as channels
* ### Messages
  * `GET /api/messages` - returns all messages
  * `GET /api/messages/:id` - returns message
  * `POST /api/messages` - creates a message
  * `DELETE /api/messages/:id` - deletes message, if owner 
