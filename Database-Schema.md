[Database Schema](https://dbdiagram.io/d/60621262ecb54e10c33dcf0f)

[[https://github.com/OByrnes/TailTracker/blob/main/Images/TailTrack.png|alt=databaseSchema]]


Table users{
  id  int [pk, increment]
  name varcharacter
  email varcharacter unique
  
}

Table dogs {
  id int [pk, increment]
  userId integer [ref: < users.id]
  breed_id integer [ref: < breed.id]
  name varcharacter
  description text
  dogImg string
  
}
Table breed {
  id int [pk, increment]
  avgActivityLevel integer
  name string
  bred_for string
  life_span string
  breed_group string
  weight string
  height object
}

Table dogActivities {
  id int [pk, increment]
  typeId integer [ref: > AcitivityType.id]
  dogId integer [ref: < dogs.id]
  date datetime
}

Table AcitivityType{
  id integer [pk]
  type enum
  unit string
  exersion integer
}
enum AcitivityTypeList {
  walk
  run
  bikeride
  dog_park
  playtime_with_dog_friends
  playtime_with_human_friend
  other
}
