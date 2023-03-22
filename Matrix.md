## Aosus Telegram groups custom settings

### change from username to MXID

To prevent spoofing by using multiple servers or changing used names.  
We will expose the full MXID, so it can't be faked.  
  
Here is the command used in the room to use MXIDs instead of usernames or display names.

```
!tg config set message_formats m.text: "<pre>$sender_mxid:</pre>  $message"
m.file: "<pre>$sender_mxid:</pre> ارسل ملف  $message"
m.image: "<pre>$sender_mxid:</pre> ارسل صورة:  $message"
m.audio: "<pre>$sender_mxid:</pre> ارسل ملف صوتي:  $message"
m.video: "<pre>$sender_mxid:</pre> ارسل مقطع مرئي:  $message"
m.location: "<pre>$sender_mxid:</pre> ارسل موقع جيوغرافي:  $message"
m.notice: "<pre>$sender_mxid:</pre>: $message"
m.emote: "* <pre>$sender_mxid:</pre> $message"
```

### mute join, leave and name change events

These are annoying in public groups and are being hidden in the telegram chat.  
To mute these events from being forwarded.

```
!tg config set state_event_formats join: ""
leave: ""
name_change: "" 
```