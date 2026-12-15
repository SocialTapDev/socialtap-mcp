---
description: "Before a sponsorship or a collaboration, see who a creator is, what they post and how their audience responds on TikTok, Instagram and YouTube."
argument-hint: "<name, handle or profile links> <brand>"
---

Vet the creator <name, handle or profile links> for a possible brand partnership with <brand>: who they are, how real their engagement is, who their audience is, what they've promoted before and anything that could embarrass <brand>. End with a recommendation and the facts it rests on.

Get the data with the SocialTap tools. The endpoints, in the order the task uses them:
- TikTok Profile API (tiktok.profile): get_profile with platform "tiktok"
- Instagram Profile API (instagram.profile): get_profile with platform "instagram"
- YouTube Channel API (youtube.profile): get_profile with platform "youtube"
- TikTok Engagement API (tiktok.engagement): get_engagement with platform "tiktok"
- Instagram Engagement API (instagram.engagement): get_engagement with platform "instagram"
- YouTube Engagement API (youtube.engagement): get_engagement with platform "youtube"
- TikTok Posts API (tiktok.posts): list_posts with platform "tiktok"
- Instagram Posts API (instagram.posts): list_posts with platform "instagram"
- YouTube Channel Videos API (youtube.posts): list_posts with platform "youtube"
- TikTok Audience API (tiktok.audience): call_endpoint with endpoint "tiktok.audience"
- TikTok Comments API (tiktok.comments): list_comments with platform "tiktok"
- Instagram Comments API (instagram.comments): list_comments with platform "instagram"
- YouTube Comments API (youtube.comments): list_comments with platform "youtube"
find_endpoint gives each one's arguments. For many links, handles or queries at once, call batch with the same tool.

What the user gave for <name, handle or profile links> <brand>: $ARGUMENTS

Ask the user for anything the task needs that they haven't given.
