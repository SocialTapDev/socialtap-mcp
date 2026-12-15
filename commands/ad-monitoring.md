---
description: "See what competitors advertise on Meta, TikTok, Google and LinkedIn: the offers they repeat, the ads they keep running and what changed since you looked."
argument-hint: "<competitor names or keywords> <countries> <last report date>"
---

Build an ad intelligence report on <competitor names or keywords> in <countries>: what each competitor runs on Meta, TikTok, Google and LinkedIn, which ads have run longest, and the offers, angles and calls to action they repeat. List what is new since <last report date>, if I give you one.

Get the data with the SocialTap tools. The endpoints, in the order the task uses them:
- Facebook Ad Library Advertiser Search API (facebook.search_advertisers): search with platform "facebook", type "advertisers"
- Facebook Ad Library Advertiser Ads API (facebook.ads): call_endpoint with endpoint "facebook.ads"
- Facebook Ad Library Search API (facebook.search_ads): search with platform "facebook", type "ads"
- TikTok Ad Library Search API (tiktok.search_ads): search with platform "tiktok", type "ads"
- Google Ads Transparency Center Advertiser Search API (google.search_advertisers): search with platform "google", type "profiles"
- Google Ads Transparency Center Advertiser Ads API (google.ads): call_endpoint with endpoint "google.ads"
- LinkedIn Ad Library Search API (linkedin.search_ads): search with platform "linkedin", type "ads"
- Facebook Ad Transcript API (facebook.ad_transcript): call_endpoint with endpoint "facebook.ad_transcript"
find_endpoint gives each one's arguments. For many links, handles or queries at once, call batch with the same tool.

What the user gave for <competitor names or keywords> <countries> <last report date>: $ARGUMENTS

Ask the user for anything the task needs that they haven't given.
