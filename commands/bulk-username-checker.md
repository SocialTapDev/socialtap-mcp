---
description: "Check a whole list of usernames on Instagram, TikTok, Discord, Roblox, X and Telegram: which are free, which are taken and why."
argument-hint: "<my app or script> <the names> <platforms>"
---

Add a bulk username check to <my app or script>. For each of <the names>, find out whether it can be registered on <platforms>.

Trim the list first: drop duplicates and a leading @, and lowercase each name. Send one request per name and platform, several at a time, and store the name, the platform, is_available, reason, basis and when you checked.

Keep three outcomes apart: free, not free (with its reason) and not known. An is_available that comes back null and a request that failed both mean not known, so never count them as free. Send failed names again later.

Show the names that are free on every platform first. Say how sure each one is: signup_check is the platform's own answer, and account_lookup means nobody was found at the name. Check a name again right before someone registers it, because nothing holds it.

Get the data with the SocialTap tools. The endpoints, in the order the task uses them:
- Instagram Username Availability API (instagram.username): call_endpoint with endpoint "instagram.username"
- TikTok Username Availability API (tiktok.username): call_endpoint with endpoint "tiktok.username"
- Discord Username Availability API (discord.username): call_endpoint with endpoint "discord.username"
- Roblox Username Availability API (roblox.username): call_endpoint with endpoint "roblox.username"
- X (Twitter) Username Availability API (x.username): call_endpoint with endpoint "x.username"
- Telegram Username Availability API (telegram.username): call_endpoint with endpoint "telegram.username"
find_endpoint gives each one's arguments. For many links, handles or queries at once, call batch with the same tool.

What the user gave for <my app or script> <the names> <platforms>: $ARGUMENTS

Ask the user for anything the task needs that they haven't given.
