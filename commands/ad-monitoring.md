---
description: "See what competitors advertise on Meta, TikTok and Google: the offers they repeat, the creatives they keep running and what changed since you last looked."
argument-hint: "<competitor names or keywords> <countries> <last report date>"
---

Build an ad intelligence report on <competitor names or keywords> in <countries>.

For each competitor:
- Search Meta's Ad Library for their name and their main product keywords, active ads first, and page through the results until they stop matching the competitor.
- Search TikTok's Ad Library the same way. It covers ads shown in Europe, so say so when a competitor has nothing there.
- Find them as an advertiser in Google's Ads Transparency Center, then list that advertiser's ads.

Then report, per competitor:
- How many ads are active on each network, and when the oldest of them started: long-running ads are the ones that work for them.
- The offers, angles and calls to action they repeat, quoting the ad copy.
- The formats they use, and where the ads run.
- What is new since <last report date>, if I give you one.

Finish with what the competitors have in common and where they differ, and keep the ad links so I can open each one.

Get the data with the SocialTap tools. The endpoints, in the order the task uses them:
- Facebook Ad Library Search API (facebook.search_ads): search with platform "facebook", type "ads"
- TikTok Ad Library Search API (tiktok.search_ads): search with platform "tiktok", type "ads"
- Google Ads Transparency Center Advertiser Search API (google.search_advertisers): search with platform "google", type "profiles"
- Google Ads Transparency Center Advertiser Ads API (google.ads): call_endpoint with endpoint "google.ads"
find_endpoint gives each one's arguments. For many links, handles or queries at once, call batch with the same tool.

What the user gave for <competitor names or keywords> <countries> <last report date>: $ARGUMENTS

Ask the user for anything the task needs that they haven't given.
