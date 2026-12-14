# Alquila.do Claude plugin

Plugin for [Alquila.do](https://www.alquila.do), the real estate marketplace for the Dominican Republic. It bundles skills and a remote MCP connector so Claude can search published rentals and sales, show listing links with price and location, and — after the user signs in with Alquila.do — create a draft, upload photos, review listing quality, and publish.

This package is intended for Anthropic’s plugin directory (claude.ai, Cowork, and Claude Code). Source lives at [github.com/alquila-do/claude-plugin](https://github.com/alquila-do/claude-plugin).

## What it does

- Search apartments, houses, and other listings by city, neighborhood, price, and bedrooms (no account required).
- Open the same filters on alquila.do via a marketplace URL.
- Help landlords publish their own listing with OAuth (draft → photos → quality check → publish only after confirmation).

It does not search properties outside the Dominican Republic or on other platforms.

## MCP server

Remote HTTP MCP: `https://www.alquila.do/mcp/public`

Declared in `.mcp.json` with `type: http`. Public search tools need no login. Write tools require Alquila.do OAuth (scope `write`).

## Skills

| Skill | When to use |
| --- | --- |
| `search-properties` | Find rentals or sales in the catalog |
| `publish-property` | Create and publish the user’s own listing |

## Privacy and support

- Website: https://www.alquila.do
- Privacy: https://www.alquila.do/politicas/privacidad
- Terms: https://www.alquila.do/politicas/terminos-de-servicio
- Support: hola@alquila.do

## License

MIT — see [LICENSE](LICENSE).
