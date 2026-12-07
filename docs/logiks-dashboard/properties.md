---
id: properties
title: Properties Reference
---

# Properties Reference

## Top-Level Dashboard Properties

| Property | Type | Required | Description |
| :--- | :--- | :---: | :--- |
| `title` | `string` | No | Dashboard header title. |
| `cards` | `Record<string, CardConfig>` | **Yes** | Map of card IDs to card configurations. |
| `filters` | `Record<string, FormField>` | No | Filter bar field definitions. |
| `config` | `DashboardConfig` | No | `{ show_filter_button?: boolean, dynamic_filter_dropdowns?: boolean }`. |
| `actions` | `Record<string, DashboardAction>` | No | Header action buttons (`{ label: string, icon?: string }`). |
| `module_refid` | `string` | No | Module identifier passed to SQL query registration (`srcid`). |
| `endPoints` | `SqlEndpoints` | No | API/SQL endpoint URLs and `accessToken` (injected by host). |

---

## Card Properties (`CardConfig`)

| Property | Type | Description |
| :--- | :--- | :--- |
| `title` | `string` | Card header title. |
| `width` | `number` | Grid column span `1`–`12` (default `6`). |
| `height` | `number` | Card/chart/table height in pixels. |
| `row_span` | `number` | Grid row span `1`–`6`. |
| `config` | `object` | Card type and rendering configuration (`type`, `valueKey`, `categoryKey`, `options`, etc.). |
| `source` | `object` | Data source (`sql`, `api`, or `method`). |
| `filters` | `Record<string, any>` | Filter keys this card subscribes to. |
| `cards` | `Record<string, CardConfig>` | Nested child cards (turns the card into a container/carousel). |
| `type` | `"simple" \| "carousel"` | Layout mode when `cards` is present. |
| `icon` | `string` | FontAwesome icon class for card header. |
| `icon_bg_color` | `string` | Icon badge background color. |
| `icon_color` | `string` | Icon foreground color. |
| `bg_color` | `string` | Card background color. |
| `text_color` | `string` | Card text color. |
| `description` | `string` | Info popover text shown via an eye icon in the card header. |
| `url` | `string` | Action URL passed to `handleAction` on card click. |
| `show_more_link` | `string` | Footer link URL. |
| `show_more_text` | `string` | Footer link label. |
| `imageKey` | `string` | Image URL key for `photoframe` cards. |
| `captionKey` | `string` | Caption key for `photoframe` cards. |
