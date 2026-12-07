---
id: card-types
title: Card & Chart Types
---

# Card & Chart Types

Every entry inside `cards` is positioned on a **12-column responsive grid** using `width` (`1`–`12`, default `6`), `height` (in pixels), and optional `row_span` (`1`–`6`).

---

## KPI & Number Cards

### `number` / `count`
Displays a single prominent metric, optional subtitle `label`, and optional trend `delta` badge.

```json
"card1": {
  "title": "Open Tickets",
  "width": 3,
  "height": 150,
  "icon": "fa-solid fa-folder-open",
  "icon_bg_color": "#FEF3C7",
  "icon_color": "#D97706",
  "config": {
    "type": "number",
    "valueKey": "count"
  },
  "source": { "type": "sql", "queryid": "tickets.open.count" }
}
```

### `number_row`
Displays multiple metrics side-by-side in a horizontal grid with vertical dividers.

```json
"config": {
  "type": "number_row",
  "titleKey": "title",
  "valueKey": "value"
}
```

### `number_column`
Displays multiple metrics stacked vertically with horizontal dividers.

```json
"config": {
  "type": "number_column",
  "titleKey": "title",
  "valueKey": "value"
}
```

### `number_square`
Displays metrics in a 2-column grid of square tiles.

```json
"config": {
  "type": "number_square",
  "titleKey": "title",
  "valueKey": "value"
}
```

---

## Data Grid (`grid`)

Renders a scrollable table from an array of row objects.

```json
"recent_tickets": {
  "title": "Recent Tickets",
  "width": 12,
  "height": 350,
  "config": {
    "type": "grid",
    "search": true
  },
  "source": { "type": "api", "method": "POST", "endpoint": "/api/tickets/recent" }
}
```

**Built-in grid features:**
- **Inline Search**: Set `"search": true` in `config` to enable client-side filtering across all columns.
- **Automatic Status/Priority Badges**: Columns matching `/status|priority/i` render colored pill badges (`new`, `open`, `wip`, `closed`, `resolved`, `reopen`, `forwarded`, `hold`, `low`, `medium`, `high`, `unknown`).
- **Date & Aging Formatting**: Columns matching `/date|created|updated|time/i` with ISO timestamps format as relative aging (e.g., `23d 4h`) or `DD Mon YYYY`.

---

## Content (`content`) & Photo Frame (`photoframe`)

### `content`
Renders plain text or sanitized HTML blocks:

```json
"announcements": {
  "title": "Release Notes",
  "width": 6,
  "config": {
    "type": "content",
    "contentKey": "content",
    "contentType": "html"
  },
  "source": { "type": "method", "method": "getAnnouncement" }
}
```

### `photoframe`
Renders an image card with a gradient overlay and caption:

```json
"site_photo": {
  "title": "Site Progress",
  "width": 4,
  "height": 220,
  "imageKey": "image",
  "captionKey": "caption",
  "config": { "type": "photoframe" },
  "source": { "type": "method", "method": "getPhoto" }
}
```

---

## Custom React Component (`component`)

Renders a component registered in the host's `components` prop:

```json
"custom_widget": {
  "title": "Activity Feed",
  "width": 6,
  "config": {
    "type": "component",
    "component": "ActivityFeed",
    "params": { "limit": 5 }
  }
}
```

---

## Charts (`line`, `bar`, `pie`, and `logiks-chart`)

Any `config.type` other than the built-in types above is rendered by `LogiksChart` (backed by ECharts).

### Line Chart
```json
"config": {
  "type": "line",
  "categoryKey": "date",
  "valueKey": "count",
  "seriesKey": "status",
  "options": {
    "tooltip": { "trigger": "axis" },
    "legend": { "show": true },
    "xAxis": { "type": "category" },
    "yAxis": { "type": "value" },
    "series": [{ "smooth": false }]
  }
}
```

### Bar Chart
```json
"config": {
  "type": "bar",
  "categoryKey": "department",
  "valueKey": "count",
  "seriesName": "Tickets",
  "options": {
    "tooltip": { "trigger": "axis" },
    "xAxis": { "type": "value" },
    "yAxis": { "type": "category" }
  }
}
```

### Pie, Donut & Semi-Donut
```json
"config": {
  "type": "pie",
  "subType": "donut",
  "categoryKey": "priority",
  "valueKey": "count",
  "options": {
    "tooltip": { "trigger": "item" },
    "legend": { "bottom": "0%", "left": "center" },
    "series": [{ "radius": ["40%", "70%"] }]
  }
}
```
For `"semi-donut"`, set `"subType": "semi-donut"` and configure `series[0]` with `"center": ["50%", "70%"]`, `"startAngle": 180`, and `"endAngle": 360`.

---

## Layout & Nested Containers

- **Layout-only cards**: `"config": { "type": "header" }`, `"subheader"`, or `"divider"` (span all 12 columns, no `source` required).
- **Nested / Carousel cards**: Replace `config` and `source` with a `cards` map and optional `"type": "simple" | "carousel"`.
