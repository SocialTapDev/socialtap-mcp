---
description: "Collect the opening lines of the videos that broke out on a topic on TikTok, YouTube and Instagram, quoted from their transcripts and grouped by kind of hook."
argument-hint: "<topic> <platforms> <my angle>"
---

Collect the hooks of the videos about <topic> that broke out on <platforms>: what each says in its first seconds, quoted from its transcript, with its views and how far it beat its creator's usual. Group the hooks by type, say which types won, and write new hooks for <my angle> in the patterns that worked.

Get the data with the SocialTap tools. The endpoints, in the order the task uses them:
- TikTok Search API (tiktok.search_posts): search with platform "tiktok", type "posts"
- YouTube Search API (youtube.search_posts): search with platform "youtube", type "posts"
- Instagram Search API (instagram.search_posts): search with platform "instagram", type "posts"
- TikTok Transcript API (tiktok.transcript): get_transcript with platform "tiktok"
- YouTube Transcript API (youtube.transcript): get_transcript with platform "youtube"
- Instagram Reels Transcript API (instagram.transcript): get_transcript with platform "instagram"
find_endpoint gives each one's arguments. For many links, handles or queries at once, call batch with the same tool.

What the user gave for <topic> <platforms> <my angle>: $ARGUMENTS

Ask the user for anything the task needs that they haven't given.
