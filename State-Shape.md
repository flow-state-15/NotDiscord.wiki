# Slices of State

* state: {
    * server: {}
    * channels: {}
    * messages: {}
    * members: {}
* }


## Example State for viewing a Server

* state: {
    * server: {} 10 keys (one for each server you're apart of)
    * channels: {} 8 keys (one for each channel for the server)
    * messages: {} 34 keys (one for each message in the channel (server channel))
    * members: {} 9 keys (one for each member in the server)
* }

## Example State for viewing a Group

* state: {
    * server: {} 10 keys (one for each server you're apart of)
    * channels: {} 19 keys (one for each of your personal channels)
    * messages: {} 34 keys (one for each message in the channel (group chat))
    * members: {} 3 keys (one for each member in the group)
* }

## Example State for viewing a DM

* state: {
    * server: {} 10 keys (one for each server you're apart of)
    * channels: {} 19 keys (one for each of your personal channels)
    * messages: {} 45 keys (one for each message in the channel (DM))
    * members: {} 2 keys (one for each member in the group)
* }