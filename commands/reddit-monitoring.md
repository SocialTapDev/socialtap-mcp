---
description: "Watch Reddit for a brand, a product or a problem people want solved: new posts and comments that mention it, the subreddits they're in and how they're voted."
argument-hint: "<brand, product or problem> <keywords> <subreddits> <days> <IDs or links already handled>"
---

Watch Reddit for mentions of <brand, product or problem> and tell me which ones need an answer.

Search Reddit posts and comments for each of these keywords: <keywords>, newest first. Also read the newest posts in these subreddits: <subreddits>. Skip anything older than <days> days and anything I have already seen: <IDs or links already handled>.

For each match, read the post's comments to see whether someone already answered it well.

Then give me one table, a row per match, with the link, subreddit, author, date, score, the sentence that mentions the keyword, whether it asks for a recommendation or reports a problem, and whether it already has a good answer. Put the ones worth answering first, and say in a sentence why for each of the top five.

Get the data with the SocialTap tools. The endpoints, in the order the task uses them:
- Reddit Subreddit Search API (reddit.search_subreddits): search with platform "reddit", type "communities"
- Reddit Search API (reddit.search_posts): search with platform "reddit", type "posts"
- Reddit Comment Search API (reddit.search_comments): search with platform "reddit", type "comments"
- Reddit Subreddit Posts API (reddit.subreddit_posts): call_endpoint with endpoint "reddit.subreddit_posts"
- Reddit Comments API (reddit.comments): list_comments with platform "reddit"
find_endpoint gives each one's arguments. For many links, handles or queries at once, call batch with the same tool.

What the user gave for <brand, product or problem> <keywords> <subreddits> <days> <IDs or links already handled>: $ARGUMENTS

Ask the user for anything the task needs that they haven't given.
