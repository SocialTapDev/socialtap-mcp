---
description: "Pay clippers and creators on results: read the live view count of each submitted video on TikTok, Instagram, YouTube, Facebook and Rumble."
argument-hint: "<my clipping or creator campaign platform> <campaign start> <how often> <rate>"
---

Add view tracking to <my clipping or creator campaign platform>, so each payout is worked out from the views of the videos clippers submit.

When a clipper submits a link, fetch the video and store its author, publish date and views. Reject a link whose account isn't the clipper's, or that was published before <campaign start>. Then fetch every video in a live campaign again every <how often>, and store a dated reading each time.

Work out each clipper's payout from the views gained during the campaign at <rate>. Show them the readings it rests on, and hold back a video whose views jump in a way worth a look.

A video that comes back deleted or private stays at its last reading and is marked for review, and a view count that comes back null means unknown: never pay on it as if it were zero.

Get the data with the SocialTap tools. The endpoints, in the order the task uses them:
- TikTok Post API (tiktok.post): get_post with platform "tiktok"
- Instagram Post API (instagram.post): get_post with platform "instagram"
- YouTube Video API (youtube.post): get_post with platform "youtube"
- Facebook Post API (facebook.post): get_post with platform "facebook"
- Rumble Video API (rumble.post): get_post with platform "rumble"
find_endpoint gives each one's arguments. For many links, handles or queries at once, call batch with the same tool.

What the user gave for <my clipping or creator campaign platform> <campaign start> <how often> <rate>: $ARGUMENTS

Ask the user for anything the task needs that they haven't given.
