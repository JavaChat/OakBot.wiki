# New message

(event type = 1)

```json
{
  "r1" : {
    "e" : [
      {
        "event_type" : 1,
        "time_stamp" : 1498317444,
        "content" : "test",
        "id" : 76625573,
        "user_id" : 13379,
        "user_name" : "Michael",
        "room_id" : 1,
        "room_name" : "Sandbox",
        "message_id" : 37799434
      }
    ],
    "t" : 76625573,
    "d" : 1
  }
}
```

# Message edited

(event type = 2)

```json
{
  "r1" : {
    "e" : [
      {
        "event_type" : 2,
        "time_stamp" : 1498317513,
        "content" : "test4",
        "id" : 76625602,
        "user_id" : 13379,
        "user_name" : "Michael",
        "room_id" : 1,
        "room_name" : "Sandbox",
        "message_id" : 37799446,
        "message_edits" : 1
      }
    ],
    "t" : 76625602,
    "d" : 1
  }
}
```

# Message deleted

(event type = 10)

```json
{
  "r1" : {
    "e" : [
      {
        "event_type" : 10,
        "time_stamp" : 1498317513,
        "id" : 76625609,
        "user_id" : 13379,
        "user_name" : "Michael",
        "room_id" : 1,
        "room_name" : "Sandbox",
        "message_id" : 37799446,
        "message_edits" : 1
      }
    ],
    "t" : 76625609,
    "d" : 1
  }
}
```

# A message was replied to

An event with an `event_type` of 18 gets broadcast to all rooms the user is in.  In addition to this, a "new message" event gets sent to the room the message was posted in.

```json
{
  "r1" : {
    "e" : [ {
      "event_type" : 18,
      "time_stamp" : 1500148961,
      "content" : "@OakBot Test2",
      "id" : 77322110,
      "user_id" : 13379,
      "target_user_id" : 4258326,
      "user_name" : "Michael",
      "room_id" : 1,
      "room_name" : "Sandbox",
      "message_id" : 38145271,
      "parent_id" : 38145269,
      "show_parent" : true
    }, {
      "event_type" : 1,
      "time_stamp" : 1500148961,
      "content" : "@OakBot Test2",
      "id" : 77322111,
      "user_id" : 13379,
      "user_name" : "Michael",
      "room_id" : 1,
      "room_name" : "Sandbox",
      "message_id" : 38145271,
      "parent_id" : 38145269,
      "show_parent" : true
    } ],
    "t" : 77322111,
    "d" : 2
  },
  "r139" : {
    "e" : [ {
      "event_type" : 18,
      "time_stamp" : 1500148961,
      "content" : "@OakBot Test2",
      "id" : 77322110,
      "user_id" : 13379,
      "target_user_id" : 4258326,
      "user_name" : "Michael",
      "room_id" : 1,
      "room_name" : "Sandbox",
      "message_id" : 38145271,
      "parent_id" : 38145269,
      "show_parent" : true
    } ],
    "t" : 77322111,
    "d" : 2
  }
}
```

# A user was mentioned in a message

If multiple mentions exist in the message, only the first mention is considered.

An event with an `event_type` of 8 gets broadcast to all rooms the user is in.  In addition to this, a "new message" event gets sent to the room the message was posted in.

```json
{
  "r1" : {
    "e" : [ {
      "event_type" : 8,
      "time_stamp" : 1500332101,
      "content" : "One @Oak two @Steven",
      "id" : 77380914,
      "user_id" : 13379,
      "target_user_id" : 4258326,
      "user_name" : "Michael",
      "room_id" : 1,
      "room_name" : "Sandbox",
      "message_id" : 38175407
    }, {
      "event_type" : 1,
      "time_stamp" : 1500332101,
      "content" : "One @Oak two @Steven",
      "id" : 77380916,
      "user_id" : 13379,
      "user_name" : "Michael",
      "room_id" : 1,
      "room_name" : "Sandbox",
      "message_id" : 38175407
    } ],
    "t" : 77380916,
    "d" : 3
  },
  "r23262" : {
    "e" : [ {
      "event_type" : 8,
      "time_stamp" : 1500332101,
      "content" : "One @Oak two @Steven",
      "id" : 77380914,
      "user_id" : 13379,
      "target_user_id" : 4258326,
      "user_name" : "Michael",
      "room_id" : 1,
      "room_name" : "Sandbox",
      "message_id" : 38175407
    } ],
    "t" : 77380916,
    "d" : 3
  }
}
```

# Message was starred (or unstarred)

```json
{
  "r145262" : {
    "t" : 77537970,
    "d" : 10
  },
  "r1" : {
    "e" : [ {
      "event_type" : 19,
      "time_stamp" : 1500664511,
      "content" : "one",
      "id" : 77537961,
      "user_id" : 13379,
      "user_name" : "Michael",
      "room_id" : 1,
      "room_name" : "Sandbox",
      "message_id" : 38258010,
      "moved" : true
    }, {
      "event_type" : 19,
      "time_stamp" : 1500664518,
      "content" : "two",
      "id" : 77537963,
      "user_id" : 13379,
      "user_name" : "Michael",
      "room_id" : 1,
      "room_name" : "Sandbox",
      "message_id" : 38258015,
      "moved" : true
    }, {
      "event_type" : 19,
      "time_stamp" : 1500664519,
      "content" : "three",
      "id" : 77537965,
      "user_id" : 13379,
      "user_name" : "Michael",
      "room_id" : 1,
      "room_name" : "Sandbox",
      "message_id" : 38258017,
      "moved" : true
    }, {
      "event_type" : 1,
      "time_stamp" : 1500664587,
      "content" : "&rarr; <i><a href=\"http://chat.stackoverflow.com/transcript/message/38258010#38258010\">3 messages</a> moved to <a href=\"http://chat.stackoverflow.com/rooms/48058/trash\">Trash</a></i>",
      "id" : 77537967,
      "user_id" : 13379,
      "user_name" : "Michael",
      "room_id" : 1,
      "room_name" : "Sandbox",
      "message_id" : 38258054
    } ],
    "t" : 77537970,
    "d" : 10
  }
}
```

# Message was moved to another room

```json
{
  "r1" : {
    "e" : [ {
      "event_type" : 19,
      "time_stamp" : 1500339864,
      "content" : "test",
      "id" : 77383023,
      "user_id" : 13379,
      "user_name" : "Michael",
      "room_id" : 1,
      "room_name" : "Sandbox",
      "message_id" : 38176379,
      "moved" : true
    }, {
      "event_type" : 1,
      "time_stamp" : 1500339884,
      "content" : "&rarr; <i><a href=\"http://chat.stackoverflow.com/transcript/message/38176379#38176379\">1 message</a> moved to <a href=\"http://chat.stackoverflow.com/rooms/48058/trash\">Trash</a></i>",
      "id" : 77383025,
      "user_id" : 13379,
      "user_name" : "Michael",
      "room_id" : 1,
      "room_name" : "Sandbox",
      "message_id" : 38176382
    } ],
    "t" : 77383026,
    "d" : 4
  }
}
```

# User entered room

```json
{
  "r1" : {
    "e" : [ {
      "event_type" : 3,
      "time_stamp" : 1500331806,
      "id" : 77380786,
      "user_id" : 13379,
      "target_user_id" : 13379,
      "user_name" : "Michael",
      "room_id" : 1,
      "room_name" : "Sandbox"
    } ],
    "t" : 77380786,
    "d" : 1
  }
}
```

# User left room

```json
{
  "r1" : {
    "e" : [ {
      "event_type" : 4,
      "time_stamp" : 1500331721,
      "id" : 77380764,
      "user_id" : 13379,
      "target_user_id" : 13379,
      "user_name" : "Michael",
      "room_id" : 1,
      "room_name" : "Sandbox"
    } ],
    "t" : 77380764,
    "d" : 11
  }
}
```