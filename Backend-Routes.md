# Servers

* GET - `/servers/:serverId`- get one specific server
* GET - `/servers/byUser/:userId` - get all servers that a user is in
* POST - `/servers` - Creating a server
* PUT - `/servers/:serverId` - Updating a server: name, icon, ownerId
* DELETE - `/servers/:serverId` - Deleting the server

# Channels

* GET - `/channels/:channelId`- get one specific channel
* GET - `/channels/byUser/:userId` - get all personal channels a user belongs to
* GET - `/channels/byServer/:serverId` - get all channels that belong to a server
* POST - `/channels` - Creating a channel
* PUT - `/channels/:channelId` - Updating a channel: name
* DELETE - `/channels/:channelId` - Deleting the channel

# Users

* GET - `/users/:userId` - get one specific user
* GET - `/users/byChannel/:channelId` - get all users that belong to a channel
* GET - `/users/byServer/:serverId` - get all users that belong to a server
* POST - `/users` - Signing up as a new user
* PUT - `/users/:userId` - Updating user info: avatar, tagged_name, (password ?)
* DELETE - `/users/:userId` - Deleting your account

# Messages

* GET - `/messages/byChannel/:channelId` - get all messages of a channel
* POST - `/messages` - write and send a new message to a channel
* PUT - `/messages/:messageId` - edit the content of a message
* DELETE - `/messages/:messageId` - delete a message