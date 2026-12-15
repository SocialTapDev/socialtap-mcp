---
description: "Find the posts that beat their creator's usual numbers on YouTube, TikTok and Instagram, in one account or a whole niche, and why they worked."
argument-hint: "<account or niche> <platforms>"
---

Find the outlier posts for <account or niche> on <platforms>: the posts that got far more views than their creator usually gets. Explain why each one worked, say what the winners have in common, and suggest posts to make next.

Get the data with the SocialTap tools. The endpoints, in the order the task uses them:
- YouTube Engagement API (youtube.engagement): get_engagement with platform "youtube"
- YouTube Channel Videos API (youtube.posts): list_posts with platform "youtube"
- TikTok Posts API (tiktok.posts): list_posts with platform "tiktok"
- Instagram Reels API (instagram.reels): call_endpoint with endpoint "instagram.reels"
- YouTube Search API (youtube.search_posts): search with platform "youtube", type "posts"
- TikTok Search API (tiktok.search_posts): search with platform "tiktok", type "posts"
- Instagram Search API (instagram.search_posts): search with platform "instagram", type "posts"
- YouTube Transcript API (youtube.transcript): get_transcript with platform "youtube"
- TikTok Transcript API (tiktok.transcript): get_transcript with platform "tiktok"
- Instagram Reels Transcript API (instagram.transcript): get_transcript with platform "instagram"
find_endpoint gives each one's arguments. For many links, handles or queries at once, call batch with the same tool.

What the user gave for <account or niche> <platforms>: $ARGUMENTS

Ask the user for anything the task needs that they haven't given.
