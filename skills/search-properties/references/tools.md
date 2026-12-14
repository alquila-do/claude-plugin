# Search tool arguments

MCP server: `https://www.alquila.do/mcp/public` (no user account for these tools).

## public_search_properties

| Argument | Notes |
| --- | --- |
| `location` | Neighborhood, municipality, or province. Examples: `Piantini`, `Naco`, `Santiago`. |
| `property_type` | Free text such as `apartamento`, `casa`, `terreno`. |
| `operation_type` | `rent` or `sale`. Omit for both. |
| `min_price` / `max_price` | Integers in Dominican pesos (DOP). |
| `bedrooms` / `bathrooms` | Minimums. |

Result `data.properties` is at most 8 listings (`highlighted` first). Items include `id`, `slug`, `title`, `price`, `currency`, `location`, `url`, `image_url`, `highlighted`. No pagination. If `more_on_website` is true, offer `search_url`. Pass that array to `public_render_listings_widget`.

## public_render_listings_widget

Required: `listings` (array). Optional: `title`.

Call this **after** search or detail. Data tools must not attach a widget template. If the client cannot show cards, the tool still returns structured listing data; keep summarizing with https links.

## public_get_property_detail

Identify the listing with `slug` or `id` from a previous search. Then you may call the widget with a one-item `listings` array.

## public_generate_search_url

Returns a marketplace URL the user can open in the browser. Use the same filters as the search.
