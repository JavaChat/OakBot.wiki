New message:

```json
{
  "r1":{
    "e":[
      {
        "event_type":1,
        "time_stamp":1498317444,
        "content":"test",
        "id":76625573,
        "user_id":13379,
        "user_name":"Michael",
        "room_id":1,
        "room_name":"Sandbox",
        "message_id":37799434
      }
    ],
    "t":76625573,
    "d":1
  }
}
```

Edited message:

```json
{
  "r1":{
    "e":[
      {
        "event_type":2,
        "time_stamp":1498317513,
        "content":"test4",
        "id":76625602,
        "user_id":13379,
        "user_name":"Michael",
        "room_id":1,
        "room_name":"Sandbox",
        "message_id":37799446,
        "message_edits":1
      }
    ],
    "t":76625602,
    "d":1
  }
}
```

Deleted message:

```json
{
  "r1":{
    "e":[
      {
        "event_type":10,
        "time_stamp":1498317513,
        "id":76625609,
        "user_id":13379,
        "user_name":"Michael",
        "room_id":1,
        "room_name":"Sandbox",
        "message_id":37799446,
        "message_edits":1
      }
    ],
    "t":76625609,
    "d":1
  }
}
```
