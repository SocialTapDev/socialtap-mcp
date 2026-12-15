---
description: "Turn a YouTube video, a podcast episode or a TikTok into posts for other platforms from its timed transcript: clips to cut, a thread and a LinkedIn post."
argument-hint: "<video or episode link> <platforms>"
---

Turn <video or episode link> into posts for <platforms>: the moments worth clipping with their start and end times, and a draft for each platform in its own format, every claim and quote taken from what the speaker said. Use the comments, when it has them, to see which parts landed with the audience.

Get the data with the SocialTap tools. The endpoints, in the order the task uses them:
- YouTube Video API (youtube.post): get_post with platform "youtube"
- YouTube Transcript API (youtube.transcript): get_transcript with platform "youtube"
- TikTok Transcript API (tiktok.transcript): get_transcript with platform "tiktok"
- Instagram Reels Transcript API (instagram.transcript): get_transcript with platform "instagram"
- Spotify Podcast Transcript API (spotify.transcript): get_transcript with platform "spotify"
- Apple Podcasts Transcript API (applepodcasts.transcript): get_transcript with platform "applepodcasts"
- YouTube Comments API (youtube.comments): list_comments with platform "youtube"
find_endpoint gives each one's arguments. For many links, handles or queries at once, call batch with the same tool.

What the user gave for <video or episode link> <platforms>: $ARGUMENTS

Ask the user for anything the task needs that they haven't given.
