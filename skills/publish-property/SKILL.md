---
name: publish-property
description: Help a landlord create and publish a listing on Alquila.do. Use when the user wants to publish, list, or upload photos for their apartment or house. Requires Alquila.do OAuth. Do not use for searching the public catalog.
---

# Publish a listing on Alquila.do

Use this skill only when the user wants to **create or publish their own** property. Public search belongs in `search-properties`.

Write tools require the user's Alquila.do account (OAuth). If the client shows a sign-in prompt or returns auth guidance, wait; do not invent a user.

## Safety

- Do not publish until the user confirms the draft looks correct.
- Do not invent location IDs, type IDs, prices, or photos.
- Do not upload images the user did not provide.
- If a tool returns `isError` or `error_code`, explain it and stop. Common codes: `listing_limit_reached` (`next_step: manage_on_website` — point the user to manage or unpublish listings on alquila.do; do not pitch plan upgrades), `identity_verification_required`, `not_found`.

## Workflow

Follow [references/publish-checklist.md](references/publish-checklist.md).

1. `public_get_auth_status`. If not authenticated, share `oauth_authorize_url` or `register_url` and stop until they connect.
2. Collect: property type, country/province/municipality, description (50+ characters), rent and/or sale price, deposit mode when there is rent, bedrooms/baths if relevant, at least one photo.
3. Resolve catalogs with `public_list_property_types`, `public_list_countries`, `public_list_currencies`, `public_search_locations`, `public_list_amenities`. Use returned IDs. `country_id` comes from `public_search_locations` or `public_list_countries` — never guess `1`.
4. `public_create_rental_unit` (draft `unlisted`).
5. `public_update_rental_unit` for remaining fields (prices, deposit, amenities).
6. `public_upload_photos` with `slug` plus the user's image attachments or public image URLs in `photos`. Prefer client-provided download URLs; do not invent base64. Max 10 photos, 5 MB each. At least one photo is required before publish.
7. Show `view_url`, `edit_url`, and call `public_get_listing_quality` with the slug. Share `quality.percent`. If it is below `quality.threshold` (90), share `quality.suggestions` and invite the user to improve (photos, longer description, features, video, documents). After each change, call `public_get_listing_quality` again so they can see if the score went up.
8. `public_publish_rental_unit` only after they confirm.

Use `public_my_properties` if they ask what they already have listed. Use `public_get_listing_quality` whenever they ask how good the listing is.

## Out of scope

- Do not search the public marketplace here except to look up location names.
- Do not change another user's listings.
