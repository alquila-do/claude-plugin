---
name: search-properties
description: Find rental or sale listings in the Dominican Republic on Alquila.do. Use when the user wants apartments, houses, or land by city, neighborhood, price, or bedrooms (Piantini, Santiago, Naco, Santo Domingo). Do not use for publishing a listing.
---

# Search properties on Alquila.do

Use this skill when the user wants to **find** housing in the Dominican Republic. Search is public: do not ask them to sign in.

## Tools

Live catalog only. Never invent listings, prices, or URLs.

1. Optional: `public_search_locations` if the place name is ambiguous.
2. `public_search_properties` with the filters you have (`location`, `property_type`, `operation_type` = `rent` or `sale`, `min_price` / `max_price` in DOP, `bedrooms`, `bathrooms`). Promoted listings (`highlighted: true`) come first. Max 8 results, no pagination; if `more_on_website` is true, send the user to `search_url`.
3. `public_render_listings_widget` with the returned `properties` (or a filtered subset). Pass `id`, `title`, `price`, `url`, `image_url`, `location`, `highlighted`. If the client does not render the widget UI, still summarize results with links.
4. Optional: `public_get_property_detail` for one listing the user asks about.
5. Optional: `public_generate_search_url` so they can open the same filters on the website.

See [references/tools.md](references/tools.md) for argument names.

## Workflow

1. If city/neighborhood, budget, or rent vs sale is missing, ask **one** clarifying question. If they already gave enough, search immediately.
2. Call `public_search_properties`. If the location is not recognized, say so and offer nearby names from `public_search_locations`.
3. After a successful search, call `public_render_listings_widget` so clients that support listing cards can show them. Do not skip it only because you already summarized the text.
4. In the message, mention at most **3** listings (price, area, link), preferring `highlighted: true`. Point to cards or remaining links for the rest. Do not imply a listing is featured unless `highlighted` is true.
5. Do not claim a listing is available, exclusive, or verified unless the tool payload says so.
6. If the user then asks to publish their own property, switch to the `publish-property` skill.

## Out of scope

- Do not create, update, or publish listings in this skill.
- Do not scrape other sites. Alquila.do tools are the source of truth.
