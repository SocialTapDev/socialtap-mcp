---
description: "Find creators in a niche across TikTok, Instagram, YouTube and Threads, then enrich each one with their audience, engagement rate, niches and links."
argument-hint: "<niche> <campaign or product> <audience size>"
---

Find creators who post about <niche> for <campaign or product>, with <audience size> followers. Give me one table, a row per creator, ranked by how well each fits, with their audience, engagement rate, niches and links, and say why the top ones fit.

Get the data with the SocialTap tools. The endpoints, in the order the task uses them:
- TikTok User Search API (tiktok.search_profiles): search with platform "tiktok", type "profiles"
- Instagram User Search API (instagram.search_profiles): search with platform "instagram", type "profiles"
- YouTube Channel Search API (youtube.search_profiles): search with platform "youtube", type "profiles"
- Threads User Search API (threads.search_profiles): search with platform "threads", type "profiles"
- Instagram Similar Accounts API (instagram.similar_profiles): call_endpoint with endpoint "instagram.similar_profiles"
- TikTok Profile API (tiktok.profile): get_profile with platform "tiktok"
- Instagram Profile API (instagram.profile): get_profile with platform "instagram"
- YouTube Channel API (youtube.profile): get_profile with platform "youtube"
- Threads Profile API (threads.profile): get_profile with platform "threads"
- TikTok Engagement API (tiktok.engagement): get_engagement with platform "tiktok"
- Instagram Engagement API (instagram.engagement): get_engagement with platform "instagram"
- YouTube Engagement API (youtube.engagement): get_engagement with platform "youtube"
- TikTok Audience API (tiktok.audience): call_endpoint with endpoint "tiktok.audience"
find_endpoint gives each one's arguments. For many links, handles or queries at once, call batch with the same tool.

What the user gave for <niche> <campaign or product> <audience size>: $ARGUMENTS

Ask the user for anything the task needs that they haven't given.
