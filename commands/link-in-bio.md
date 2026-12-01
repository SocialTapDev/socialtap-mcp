---
description: "Fill in a user's page at sign-up: paste a handle and get their picture, bio, links and latest posts from TikTok, Instagram, YouTube or Threads."
argument-hint: "<my link-in-bio or creator tool> <how often>"
---

Add a step to the sign-up of <my link-in-bio or creator tool> that fills in the user's page from their social accounts.

Ask for a handle or profile link on each platform they use. Fetch each public profile and its latest posts, then prefill their display name, picture, bio and links, and show a grid of their recent posts. Let them change anything before saving.

Tell them plainly when an account is private or can't be found, and let them carry on without it. Refresh each connected account every <how often>, so the page stays current without them touching it.

Get the data with the SocialTap tools. The endpoints, in the order the task uses them:
- TikTok Profile API (tiktok.profile): get_profile with platform "tiktok"
- Instagram Profile API (instagram.profile): get_profile with platform "instagram"
- YouTube Channel API (youtube.profile): get_profile with platform "youtube"
- Threads Profile API (threads.profile): get_profile with platform "threads"
- TikTok Posts API (tiktok.posts): list_posts with platform "tiktok"
- Instagram Posts API (instagram.posts): list_posts with platform "instagram"
- YouTube Channel Videos API (youtube.posts): list_posts with platform "youtube"
- Threads Posts API (threads.posts): list_posts with platform "threads"
find_endpoint gives each one's arguments. For many links, handles or queries at once, call batch with the same tool.

What the user gave for <my link-in-bio or creator tool> <how often>: $ARGUMENTS

Ask the user for anything the task needs that they haven't given.
