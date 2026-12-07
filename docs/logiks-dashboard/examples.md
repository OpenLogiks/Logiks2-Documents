---
id: examples
title: Complete Examples
---

# Complete Examples

## Filtered Operations Dashboard (SQL + API + Charts + Grid)

```json
{
  "title": "Support Operations Dashboard",
  "config": {
    "show_filter_button": true
  },
  "actions": {
    "refresh": {
      "label": "Refresh",
      "icon": "fa-solid fa-rotate"
    }
  },
  "filters": {
    "from_date": {
      "label": "From Date",
      "type": "date",
      "width": 3
    },
    "to_date": {
      "label": "To Date",
      "type": "date",
      "max": "today",
      "width": 3
    },
    "department": {
      "label": "Department",
      "type": "select",
      "search": true,
      "width": 3,
      "table": "departments_tbl",
      "columns": "name as title, id as value"
    }
  },
  "cards": {
    "kpi_total": {
      "title": "Total Tickets",
      "width": 3,
      "height": 150,
      "icon": "fa-solid fa-ticket",
      "icon_bg_color": "#DBEAFE",
      "icon_color": "#2563EB",
      "config": { "type": "number", "valueKey": "count" },
      "source": { "type": "api", "method": "POST", "endpoint": "/api/tickets/total" },
      "filters": { "from_date": {}, "to_date": {}, "department": {} }
    },
    "kpi_open": {
      "title": "Open Tickets",
      "width": 3,
      "height": 150,
      "icon": "fa-solid fa-folder-open",
      "icon_bg_color": "#FEF3C7",
      "icon_color": "#D97706",
      "config": { "type": "number", "valueKey": "count" },
      "source": { "type": "sql", "queryid": "tickets.open.count" },
      "filters": { "from_date": {}, "to_date": {}, "department": {} }
    },
    "kpi_closed": {
      "title": "Closed Tickets",
      "width": 3,
      "height": 150,
      "icon": "fa-solid fa-circle-check",
      "icon_bg_color": "#DCFCE7",
      "icon_color": "#16A34A",
      "config": { "type": "number", "valueKey": "count" },
      "source": { "type": "sql", "queryid": "tickets.closed.count" },
      "filters": { "from_date": {}, "to_date": {}, "department": {} }
    },
    "kpi_sla": {
      "title": "SLA Breached",
      "width": 3,
      "height": 150,
      "icon": "fa-solid fa-triangle-exclamation",
      "icon_bg_color": "#FEE2E2",
      "icon_color": "#DC2626",
      "config": { "type": "number", "valueKey": "count" },
      "source": { "type": "method", "method": "getSlaBreachedCount" }
    },
    "chart_trend": {
      "title": "Ticket Trend",
      "width": 8,
      "height": 320,
      "config": {
        "type": "line",
        "categoryKey": "date",
        "valueKey": "count",
        "seriesKey": "status",
        "options": {
          "tooltip": { "trigger": "axis" },
          "legend": { "show": true },
          "xAxis": { "type": "category" },
          "yAxis": { "type": "value" }
        }
      },
      "source": { "type": "api", "method": "POST", "endpoint": "/api/tickets/trend" },
      "filters": { "from_date": {}, "to_date": {}, "department": {} }
    },
    "chart_priority": {
      "title": "By Priority",
      "width": 4,
      "height": 320,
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
      },
      "source": { "type": "sql", "queryid": "tickets.by_priority" },
      "filters": { "from_date": {}, "to_date": {}, "department": {} }
    },
    "table_recent": {
      "title": "Recent Tickets",
      "width": 12,
      "height": 360,
      "config": { "type": "grid", "search": true },
      "source": { "type": "api", "method": "POST", "endpoint": "/api/tickets/recent" },
      "filters": { "from_date": {}, "to_date": {}, "department": {} }
    }
  }
}
```
