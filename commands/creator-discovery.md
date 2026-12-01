---
description: "Find creators in a niche across TikTok, Instagram and Threads, then enrich each one with their audience, engagement rate and links."
argument-hint: "<niche> <campaign or product> <audience size>"
---

Find creators who post about <niche> for <campaign or product>, with at least <audience size> followers.

Search each platform for accounts in the niche, using several ways of saying it. Fetch the public profile of every account you find, and skip private accounts, brands and anything clearly off topic. Where a platform has an engagement endpoint, fetch the engagement of the accounts that are left.

Then give me one table, a row per creator, with their handle and profile link, platform, audience size, verification, bio, the links in their bio and engagement rate.

Sort it by how well each creator fits, say in a sentence why the top ones fit, and mark anything the data doesn't show as unknown instead of guessing.

Get the data with the SocialTap tools. The endpoints, in the order the task uses them:
- TikTok User Search API (tiktok.search_profiles): search with platform "tiktok", type "profiles"
- Instagram User Search API (instagram.search_profiles): search with platform "instagram", type "profiles"
- Threads User Search API (threads.search_profiles): search with platform "threads", type "profiles"
- TikTok Profile API (tiktok.profile): get_profile with platform "tiktok"
- Instagram Profile API (instagram.profile): get_profile with platform "instagram"
- Threads Profile API (threads.profile): get_profile with platform "threads"
- TikTok Engagement API (tiktok.engagement): get_engagement with platform "tiktok"
- Instagram Engagement API (instagram.engagement): get_engagement with platform "instagram"
find_endpoint gives each one's arguments. For many links, handles or queries at once, call batch with the same tool.

What the user gave for <niche> <campaign or product> <audience size>: $ARGUMENTS

Ask the user for anything the task needs that they haven't given.
