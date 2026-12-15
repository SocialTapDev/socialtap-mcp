---
description: "Find the products that sell on TikTok Shop and Amazon: units sold, price, ratings, what buyers praise and complain about, and the TikTok videos that sell them."
argument-hint: "<product or category>"
---

Research <product or category> on TikTok Shop and Amazon: the products that sell most, at what price and rating, what buyers praise and complain about in reviews, and the TikTok videos that sell them. Rank the products, show what separates the best sellers, and name the gaps a new product could fill.

Get the data with the SocialTap tools. The endpoints, in the order the task uses them:
- TikTok Shop Search API (tiktokshop.search_products): search with platform "tiktokshop", type "products"
- TikTok Shop Product API (tiktokshop.product): call_endpoint with endpoint "tiktokshop.product"
- TikTok Shop Reviews API (tiktokshop.reviews): call_endpoint with endpoint "tiktokshop.reviews"
- Amazon Product Search API (amazon.search_products): search with platform "amazon", type "products"
- Amazon Product API (amazon.product): call_endpoint with endpoint "amazon.product"
- Amazon Reviews API (amazon.reviews): call_endpoint with endpoint "amazon.reviews"
- TikTok Search API (tiktok.search_posts): search with platform "tiktok", type "posts"
find_endpoint gives each one's arguments. For many links, handles or queries at once, call batch with the same tool.

What the user gave for <product or category>: $ARGUMENTS

Ask the user for anything the task needs that they haven't given.
