# Publish checklist

MCP server: `https://www.alquila.do/mcp/public`. Write tools use OAuth scope `write`.

## Required before `public_publish_rental_unit`

| Field | How to get it |
| --- | --- |
| `rental_unit_type_id` | `public_list_property_types` |
| `country_id`, `province_id`, `municipality_id` | `public_search_locations` (includes `country_id`) or `public_list_countries`. Never guess `country_id: 1`. |
| `description` | 50–2000 characters from the user |
| At least one price | `rent_price` and/or `selling_price` plus currency IDs from `public_list_currencies` |
| Deposit if renting | `deposit_mode`: `one_deposit`, `two_deposits`, `three_deposits`, or `no_deposits` |
| At least one photo | `public_upload_photos` |

`public_create_rental_unit` required args: `rental_unit_type_id`, `province_id`, `municipality_id`, `description`. `country_id` is optional (inferred from `province_id`).

After create/update/publish, the tool result includes:

- `view_url` — owner dashboard (`/propietario/propiedades/:slug`)
- `edit_url` — edit form (`/propietario/propiedades/:slug/edit`)
- `url` — public listing (`/propiedad/:slug`; visible only when published)
- `quality` — same score as the owner dashboard (`percent`, `threshold` 90, `checklist`, `suggestions`). Share it and invite improvements when below the threshold.

To re-check after edits without creating or publishing again, call `public_get_listing_quality` with `slug`. That is the loop: update or upload photos → get quality → show percent vs previous call.

## Photo payload

`public_upload_photos` expects `photos` as an array of objects the user provided (attachments or URLs). Pass each item with a downloadable URL when possible:

```json
{ "download_url": "https://...", "file_id": "url", "mime_type": "image/jpeg", "file_name": "naco.jpg" }
```

Do not invent base64. If the user gave a public image URL instead of an attachment, put that URL in `download_url` and a stable id in `file_id` (for example `"url"`). Do not assume OpenAI-specific `file_id` values.

## After publish

Share `url` (public listing) plus `view_url` / `edit_url` from the tool result. Do not claim the listing is live if `success` is false or `status` is still `unlisted`.
