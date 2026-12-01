---
description: "Catch what people say about a brand across TikTok, Instagram, Threads, Reddit and Rumble: new mentions, their sentiment and the posts spreading fastest."
argument-hint: "<brand, product and common misspellings> <how often>"
---

Set up monitoring for <brand, product and common misspellings> that runs every <how often> and reports what is new since the last run.

Search each platform for every term, newest first where the search can sort that way, and keep a record of the posts you have already seen so each run only reports new ones. On Reddit, search comments as well as posts.

Then report:
- The new mentions by platform, each with its link and its numbers.
- The overall sentiment and the themes, quoting a few representative posts.
- The mentions spreading fastest, and any complaint that keeps coming back.
- Anything that needs a reply today, and why.

Leave out posts that only share a word with the brand, and say how you told them apart.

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
