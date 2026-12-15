---
description: "Catch what people say about a brand across TikTok, Instagram, Threads, Reddit and Rumble: new mentions, their sentiment and the posts spreading fastest."
argument-hint: "<brand, product and common misspellings> <how often>"
---

Set up social listening for <brand, product and common misspellings> that runs every <how often> and reports what is new since the last run: the mentions by platform, the sentiment toward the brand, the themes, the posts spreading fastest and what needs a reply today.

Get the data with the SocialTap tools. The endpoints, in the order the task uses them:
- TikTok Search API (tiktok.search_posts): search with platform "tiktok", type "posts"
- Instagram Search API (instagram.search_posts): search with platform "instagram", type "posts"
- Threads Search API (threads.search_posts): search with platform "threads", type "posts"
- Reddit Search API (reddit.search_posts): search with platform "reddit", type "posts"
- Reddit Comment Search API (reddit.search_comments): search with platform "reddit", type "comments"
- Rumble Search API (rumble.search_posts): search with platform "rumble", type "posts"
find_endpoint gives each one's arguments. For many links, handles or queries at once, call batch with the same tool.

What the user gave for <brand, product and common misspellings> <how often>: $ARGUMENTS

Ask the user for anything the task needs that they haven't given.
