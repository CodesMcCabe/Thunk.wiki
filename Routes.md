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
  * `GET /api/channels` - returns all channels
  * `GET /api/channels/:id` - returns channel
  * `POST /api/channels` - creates a channel
  * `PATCH /api/channels/:id` - edits a channel, if owner
  * `DELETE /api/channels/:id` - deletes channel, if owner
* ### DirectMessages
  * `GET /api/directmessage` - returns all direct messages
  * Same routes as channels
* ### Messages
  * `GET /api/messages` - returns all messages
  * `GET /api/messages/:id` - returns message
  * `POST /api/messages` - creates a message
  * `DELETE /api/messages/:id` - deletes message, if owner 
