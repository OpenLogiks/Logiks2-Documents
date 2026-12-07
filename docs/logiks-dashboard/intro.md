---
id: intro
title: Dashboard
---

# Logiks Dashboard

## What is Logiks Dashboard?

Logiks Dashboard is a **JSON-driven dashboard and visualization engine** for Logiks modular React applications. It renders responsive 12-column dashboards with KPI cards, charts, data grids, content blocks, photo frames, custom React components, nested containers, carousels, and interactive filters—all from a single JSON configuration.

In a modular React application, developers only author the raw JSON file inside the `dashboard` directory. The host application automatically handles plugin imports, endpoint injection, custom methods, custom components, and action callbacks.

---

## Key Capabilities

- **100% JSON-Driven**: Define layouts, cards, charts, and filters without writing JSX or boilerplate.
- **3 Data Fetching Modes**: Fetch data via `sql` (registered `queryid` or inline table/columns), `api` (`GET`/`POST` endpoints), or `method` (host-provided JavaScript functions).
- **Rich Card Types**: KPI `number` / `count`, `number_row`, `number_column`, `number_square`, `grid` (with search, auto-badges, and date aging), `content` (text/HTML), `photoframe`, `component`, and layout helpers (`header`, `subheader`, `divider`).
- **ECharts-Powered Charts**: Built-in integration with `logiks-chart` supporting `line`, `bar`, `pie` (`donut`, `semi-donut`), and custom ECharts `options`.
- **Interactive & Cascading Filters**: Collapsible filter bar with `select`, `date`, `text`, `number`, `dataSelector`, `autocomplete`, multi-select, and card-level filter subscriptions.
- **Nested & Carousel Layouts**: Group cards inside nested child dashboards or interactive carousels.

---

## Documentation Structure

- [Getting Started](./getting-started.md) — Minimal dashboard JSON and core concepts
- [Data Sources](./data-sources.md) — Configuring `sql`, `api`, and `method` sources
- [Card & Chart Types](./card-types.md) — All supported KPI, grid, content, and chart cards
- [Filters & Interactivity](./filters.md) — Global filters, cascading dependencies, and card subscriptions
- [Properties Reference](./properties.md) — Complete reference of top-level and card-level properties
- [Complete Examples](./examples.md) — End-to-end dashboard JSON examples
