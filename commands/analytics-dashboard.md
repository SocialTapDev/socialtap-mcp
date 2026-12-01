---
description: "Track any public TikTok, Instagram or YouTube account in your own dashboard: follower growth, engagement rate and each new post's numbers."
argument-hint: "<my app> <accounts or how my users add theirs> <how often> <how far back>"
---

Add an analytics dashboard to <my app> that tracks <accounts or how my users add theirs>.

On a schedule of <how often>, fetch each account's public profile and engagement, and its posts newest first, stopping at the first post older than <how far back>. The API returns the numbers as they are now, so store a dated snapshot of each one yourself: the history the charts draw is the history you keep.

Then build, per account:
- Follower growth over time.
- Engagement rate over time, and its average and median views, likes and comments per post.
- Its recent posts with their numbers, marking the ones far above or below its usual.

Put accounts from different platforms side by side, using the fields they share. A number a platform doesn't report comes back as null: show it as unknown, never as zero.

Get the data with the SocialTap tools. The endpoints, in the order the task uses them:
- TikTok Profile API (tiktok.profile): get_profile with platform "tiktok"
- Instagram Profile API (instagram.profile): get_profile with platform "instagram"
- YouTube Channel API (youtube.profile): get_profile with platform "youtube"
- TikTok Posts API (tiktok.posts): list_posts with platform "tiktok"
- Instagram Posts API (instagram.posts): list_posts with platform "instagram"
- YouTube Channel Videos API (youtube.posts): list_posts with platform "youtube"
- TikTok Engagement API (tiktok.engagement): get_engagement with platform "tiktok"
- Instagram Engagement API (instagram.engagement): get_engagement with platform "instagram"
- YouTube Engagement API (youtube.engagement): get_engagement with platform "youtube"
find_endpoint gives each one's arguments. For many links, handles or queries at once, call batch with the same tool.

What the user gave for <my app> <accounts or how my users add theirs> <how often> <how far back>: $ARGUMENTS

Ask the user for anything the task needs that they haven't given.
