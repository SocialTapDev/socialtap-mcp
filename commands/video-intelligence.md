---
description: "Turn public YouTube, TikTok and Instagram videos into text your AI can use: timestamped transcripts, the comments and each video's details."
argument-hint: "<my app or AI product> <what my users want to know> <language>"
---

Add a video analysis pipeline to <my app or AI product> that takes a public video link and answers <what my users want to know>.

For each link, fetch the video's details, its transcript (in <language> if it has one, otherwise in the original language) and its comments, page by page, until you have read them all or enough to see the pattern.

Pass your model the transcript with its timestamps and the comments with their like counts, and have it return:
- A summary, and the key points in order, each with the timestamp where it starts.
- The claims, numbers and names the video mentions, quoted exactly.
- The audience's mood, the themes in the comments and the questions nobody answered.

Work only from what the data says. If a transcript is machine-generated, say so, and flag words that look misheard instead of correcting them silently.

Get the data with the SocialTap tools. The endpoints, in the order the task uses them:
- YouTube Video API (youtube.post): get_post with platform "youtube"
- TikTok Post API (tiktok.post): get_post with platform "tiktok"
- Instagram Post API (instagram.post): get_post with platform "instagram"
- YouTube Transcript API (youtube.transcript): get_transcript with platform "youtube"
- TikTok Transcript API (tiktok.transcript): get_transcript with platform "tiktok"
- Instagram Reels Transcript API (instagram.transcript): get_transcript with platform "instagram"
- YouTube Comments API (youtube.comments): list_comments with platform "youtube"
- TikTok Comments API (tiktok.comments): list_comments with platform "tiktok"
- Instagram Comments API (instagram.comments): list_comments with platform "instagram"
find_endpoint gives each one's arguments. For many links, handles or queries at once, call batch with the same tool.

What the user gave for <my app or AI product> <what my users want to know> <language>: $ARGUMENTS

Ask the user for anything the task needs that they haven't given.
