---
description: "Before a sponsorship or a collaboration, see who a creator is, what they post and how their audience responds on TikTok, Instagram and YouTube."
argument-hint: "<name, handle or profile links> <brand>"
---

Vet the creator <name, handle or profile links> for a possible brand partnership with <brand>.

For each platform where they have an account (ask me for any handle you can't find):
- Fetch the public profile: audience size, verification, bio, links and whether the account is private.
- Fetch their recent posts, newest first, covering about the last three months. Stop paging once the posts are older than that.

Then report:
- Who they are and what they post about, in a few sentences.
- Posting frequency, and how it changed over the period.
- Engagement: average and median views, likes and comments per post, and engagement relative to audience size. Point out posts far above or below their usual numbers.
- Brand safety: topics, language or partnerships that could conflict with <brand>, quoting the posts.
- Past sponsorships you can see (paid partnership labels, #ad, discount codes).
- A short recommendation, with the facts it rests on.

Mark anything the data doesn't show as unknown instead of guessing.

Get the data with the SocialTap tools. The endpoints, in the order the task uses them:
- TikTok Profile API (tiktok.profile): get_profile with platform "tiktok"
- TikTok Posts API (tiktok.posts): list_posts with platform "tiktok"
- Instagram Profile API (instagram.profile): get_profile with platform "instagram"
- Instagram Posts API (instagram.posts): list_posts with platform "instagram"
- YouTube Channel API (youtube.profile): get_profile with platform "youtube"
- YouTube Channel Videos API (youtube.posts): list_posts with platform "youtube"
find_endpoint gives each one's arguments. For many links, handles or queries at once, call batch with the same tool.

What the user gave for <name, handle or profile links> <brand>: $ARGUMENTS

Ask the user for anything the task needs that they haven't given.
