---
description: "Find creators in a niche on TikTok, Instagram and YouTube, get the emails and phone numbers each one published, and build an outreach sheet."
argument-hint: "<niche> <campaign or product> <audience size>"
---

Find creators who post about <niche> to contact about <campaign or product>, with at least <audience size> followers, and build me an outreach sheet.

Search TikTok, Instagram and YouTube for accounts in the niche, using several ways of saying it. Fetch the public profile of any account whose follower count the search doesn't show. Skip private accounts, brands, anything clearly off topic and accounts under <audience size> followers.

For each creator left, look up their contact details: the emails and phone numbers they published in their bio, on their link-in-bio page, on their website or on their other accounts. When a lookup lists another account of the same creator on these platforms, don't look that one up again.

Then give me one table, a row per creator, with their handle and profile link, platform, follower count, the email to use first (one labelled for business or booking, whose domain takes mail), their other emails, their phone numbers with WhatsApp marked, and the page each was found on. Put creators with no published email at the bottom, with their link-in-bio page or website, so I can reach them there.

Never guess an address, and mark anything the data doesn't show as unknown.

Get the data with the SocialTap tools. The endpoints, in the order the task uses them:
- TikTok User Search API (tiktok.search_profiles): search with platform "tiktok", type "profiles"
- Instagram User Search API (instagram.search_profiles): search with platform "instagram", type "profiles"
- YouTube Channel Search API (youtube.search_profiles): search with platform "youtube", type "profiles"
- TikTok Profile API (tiktok.profile): get_profile with platform "tiktok"
- Instagram Profile API (instagram.profile): get_profile with platform "instagram"
- TikTok Email Finder API (tiktok.contact): get_contact with platform "tiktok"
- Instagram Email Finder API (instagram.contact): get_contact with platform "instagram"
- YouTube Email Finder API (youtube.contact): get_contact with platform "youtube"
find_endpoint gives each one's arguments. For many links, handles or queries at once, call batch with the same tool.

What the user gave for <niche> <campaign or product> <audience size>: $ARGUMENTS

Ask the user for anything the task needs that they haven't given.
