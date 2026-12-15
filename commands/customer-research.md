---
description: "Find what people say about a problem or a product category on Reddit, Hacker News, YouTube and in Amazon reviews: pain points, what they use now, their words."
argument-hint: "<problem or product category> <what I sell>"
---

Research what people say about <problem or product category>: the pain points, what they use now and why it falls short, what they would pay for, and the words they use. Rank the pain points by how often and how strongly they come up, quote people with links, and judge buying intent against <what I sell>.

Get the data with the SocialTap tools. The endpoints, in the order the task uses them:
- Reddit Subreddit Search API (reddit.search_subreddits): search with platform "reddit", type "communities"
- Reddit Search API (reddit.search_posts): search with platform "reddit", type "posts"
- Reddit Comments API (reddit.comments): list_comments with platform "reddit"
- Reddit Comment Search API (reddit.search_comments): search with platform "reddit", type "comments"
- Hacker News Comment Search API (hackernews.search_comments): search with platform "hackernews", type "comments"
- YouTube Search API (youtube.search_posts): search with platform "youtube", type "posts"
- YouTube Comments API (youtube.comments): list_comments with platform "youtube"
- Amazon Product Search API (amazon.search_products): search with platform "amazon", type "products"
- Amazon Reviews API (amazon.reviews): call_endpoint with endpoint "amazon.reviews"
find_endpoint gives each one's arguments. For many links, handles or queries at once, call batch with the same tool.

What the user gave for <problem or product category> <what I sell>: $ARGUMENTS

Ask the user for anything the task needs that they haven't given.
