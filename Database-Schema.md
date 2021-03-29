
Table users {
  id int [pk]
  user_name varchar
  email_address varchar
  hashed_password varchar
  created_at timestamp
}

Table notifications {
  id int [pk] 
  user_id foreignkey
  channel_messages_id foreignkey
  dms_id foreignkey
  read boolean
  created_at timestamp
}

Table user_shrewdness_joins {
  id int [pk]
  user_id foreignkey
  shrewdness_id foreignkey
}

Table dms {
  id int [pk]
  user_one_id foreignkey
  user_two_id foreignkey
  message_text varchar
  message_imgs array
  created_at timestamp
 }

Table shrewdness {
  id int [pk]
  name varchar
  icon_img varchar
  description varchar
  created_at timestamp
}

Table channels {
  id int [pk]
  group_id foreignkey
  name varchar  
  created_at timestamp
}

Table channel_messages {
  id int [pk]
  channel_id foreignkey
  user_id foreignkey
  message_imgs varchar
  message_text varchar
  created_at timestamp
}

ref: dms.user_one_id - users.id
ref: dms.user_two_id - users.id
ref: user_shrewdness_joins.user_id > users.id
ref: user_shrewdness_joins.shrewdness_id > shrewdness.id
ref: channels.group_id > shrewdness.id
ref: channel_messages.channel_id > channels.id
ref: channel_messages.user_id > users.id
ref: notifications.user_id > users.id
ref: notifications.channel_messages_id - channels.id
ref: notifications.dms_id - dms.id

