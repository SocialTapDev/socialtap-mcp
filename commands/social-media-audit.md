---
description: "Audit an account on TikTok, Instagram, YouTube, X or LinkedIn: its profile, posting pace, engagement, best and worst posts, and what to fix first."
argument-hint: "<account> <platforms> <goal>"
---

Audit <account> on <platforms>: the profile itself, how often it posts, how engagement has moved, which posts and formats work best and worst, and how it compares with accounts of its size. Grade each platform, show the evidence, and list the fixes in the order they matter for <goal>.

Get the data with the SocialTap tools. The endpoints, in the order the task uses them:
- TikTok Profile API (tiktok.profile): get_profile with platform "tiktok"
- Instagram Profile API (instagram.profile): get_profile with platform "instagram"
- YouTube Channel API (youtube.profile): get_profile with platform "youtube"
- X (Twitter) Profile API (x.profile): get_profile with platform "x"
- LinkedIn Profile API (linkedin.profile): get_profile with platform "linkedin"
- TikTok Engagement API (tiktok.engagement): get_engagement with platform "tiktok"
- Instagram Engagement API (instagram.engagement): get_engagement with platform "instagram"
- YouTube Engagement API (youtube.engagement): get_engagement with platform "youtube"
- X (Twitter) Engagement API (x.engagement): get_engagement with platform "x"
- LinkedIn Engagement API (linkedin.engagement): get_engagement with platform "linkedin"
- TikTok Posts API (tiktok.posts): list_posts with platform "tiktok"
- Instagram Posts API (instagram.posts): list_posts with platform "instagram"
- YouTube Channel Videos API (youtube.posts): list_posts with platform "youtube"
- X (Twitter) User Posts API (x.posts): list_posts with platform "x"
- LinkedIn Posts API (linkedin.posts): list_posts with platform "linkedin"
find_endpoint gives each one's arguments. For many links, handles or queries at once, call batch with the same tool.

What the user gave for <account> <platforms> <goal>: $ARGUMENTS

Ask the user for anything the task needs that they haven't given.
