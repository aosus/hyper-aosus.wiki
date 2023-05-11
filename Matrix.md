## Discord

### CDN redirect
normally bridges just re-upload content to matrix for bridging.
However, this massively increases storage costs, and should be avoided as much as possible.
Luckily it's avoidable in the discord bridge.

Since the CDN links for discord images is public, we can just directly load images from it.
It's not very simple, but through a trick explained [here](https://docs.mau.fi/bridges/go/discord/direct-media.html#proxy-in-reverse-proxy), a few Caddy settings to proxy images from discord are enough.

Yes It's still going to cost us bandwidth, but most importantly no storage costs. 
Besides when bandwidth gets expensive for some reason, we can do it on the Cloudflare level, however the entire Matrix server needs to be behind Cloudflare for it to work.

## Webhook setup
go to the integration page, and create a webhook for each channel.
It should have the same profile pic and name.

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