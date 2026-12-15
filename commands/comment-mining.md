---
description: "Read the comments on a creator's, a brand's or a competitor's posts on YouTube, TikTok, Instagram and Reddit for the audience's questions, objections and needs."
argument-hint: "<posts or accounts> <what I sell>"
---

Mine the comments on <posts or accounts> for what the audience asks, wants, complains about and would buy. Rank each theme by how often it comes up, quote the comments in their own words, and say what to make or change because of it. Judge buying intent against <what I sell>.

Get the data with the SocialTap tools. The endpoints, in the order the task uses them:
- YouTube Channel Videos API (youtube.posts): list_posts with platform "youtube"
- TikTok Posts API (tiktok.posts): list_posts with platform "tiktok"
- YouTube Comments API (youtube.comments): list_comments with platform "youtube"
- TikTok Comments API (tiktok.comments): list_comments with platform "tiktok"
- Instagram Comments API (instagram.comments): list_comments with platform "instagram"
- Reddit Comments API (reddit.comments): list_comments with platform "reddit"
find_endpoint gives each one's arguments. For many links, handles or queries at once, call batch with the same tool.

What the user gave for <posts or accounts> <what I sell>: $ARGUMENTS

Ask the user for anything the task needs that they haven't given.
