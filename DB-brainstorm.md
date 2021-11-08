# DB Brainstorming

## users table

* username + random number

* email

## server table

* id

* name

## channels table

* id

* name

* server_id

## users/servers table  --joins  --?

* users_id

* server_id

## server_messages

* user_id

* channel_id

* content

* sent_date

## private_messages

* id

* sender_id - not nullable

* recipient_id - not nullable

* content - not nullable

* sent_date

## last_visited table

* id

* user_id

* server_id

* channel_id
