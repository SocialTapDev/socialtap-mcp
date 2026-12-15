---
description: "Compare a brand with its competitors on TikTok, Instagram, YouTube and LinkedIn: audience, posting pace, engagement, topics, best posts and ads."
argument-hint: "<my brand> <competitors> <platforms>"
---

Compare <my brand> with <competitors> on <platforms>: audience size, how often each posts, engagement, the formats and topics they use, their best recent posts and the ads they run. Show it side by side, explain what the leaders do differently, and recommend what <my brand> should do next.

Get the data with the SocialTap tools. The endpoints, in the order the task uses them:
- TikTok Engagement API (tiktok.engagement): get_engagement with platform "tiktok"
- Instagram Engagement API (instagram.engagement): get_engagement with platform "instagram"
- YouTube Engagement API (youtube.engagement): get_engagement with platform "youtube"
- LinkedIn Engagement API (linkedin.engagement): get_engagement with platform "linkedin"
- TikTok Posts API (tiktok.posts): list_posts with platform "tiktok"
- Instagram Posts API (instagram.posts): list_posts with platform "instagram"
- YouTube Channel Videos API (youtube.posts): list_posts with platform "youtube"
- LinkedIn Posts API (linkedin.posts): list_posts with platform "linkedin"
- Facebook Ad Library Advertiser Search API (facebook.search_advertisers): search with platform "facebook", type "advertisers"
- Facebook Ad Library Advertiser Ads API (facebook.ads): call_endpoint with endpoint "facebook.ads"
find_endpoint gives each one's arguments. For many links, handles or queries at once, call batch with the same tool.

What the user gave for <my brand> <competitors> <platforms>: $ARGUMENTS

Ask the user for anything the task needs that they haven't given.
