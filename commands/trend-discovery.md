---
description: "See what's trending now on TikTok, Instagram, YouTube and Pinterest: hashtags, sounds, searches and videos by country, and which trends fit a brand."
argument-hint: "<platforms> <country> <industry or brand>"
---

Find what's trending now on <platforms> in <country> for <industry or brand>: hashtags, sounds, searches and videos, with the numbers that show how big and how new each trend is. Pick the trends that fit <industry or brand>, show examples of each, and suggest a post for each one.

Get the data with the SocialTap tools. The endpoints, in the order the task uses them:
- TikTok Trending Hashtags API (tiktok.trending_hashtags): call_endpoint with endpoint "tiktok.trending_hashtags"
- TikTok Top Videos API (tiktok.top_posts): call_endpoint with endpoint "tiktok.top_posts"
- TikTok Trending Videos API (tiktok.trending_posts): call_endpoint with endpoint "tiktok.trending_posts"
- TikTok Hashtag API (tiktok.hashtag): call_endpoint with endpoint "tiktok.hashtag"
- TikTok Hashtag Posts API (tiktok.hashtag_posts): call_endpoint with endpoint "tiktok.hashtag_posts"
- Instagram Trending Searches API (instagram.popular_trends): call_endpoint with endpoint "instagram.popular_trends"
- YouTube Trending Shorts API (youtube.trending_posts): call_endpoint with endpoint "youtube.trending_posts"
- Pinterest Trends API (pinterest.top_trends): call_endpoint with endpoint "pinterest.top_trends"
- TikTok Sound API (tiktok.sound): call_endpoint with endpoint "tiktok.sound"
find_endpoint gives each one's arguments. For many links, handles or queries at once, call batch with the same tool.

What the user gave for <platforms> <country> <industry or brand>: $ARGUMENTS

Ask the user for anything the task needs that they haven't given.
