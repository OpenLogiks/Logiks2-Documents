---
id: getting-started
title: Getting Started
---

# Getting Started

## Minimal Dashboard Example

In a modular Logiks React application, create a JSON file in your module's `dashboard` directory:

```json
{
  "title": "Sales Overview",
  "cards": {
    "total_revenue": {
      "title": "Total Revenue",
      "width": 4,
      "height": 150,
      "icon": "fa-solid fa-indian-rupee-sign",
      "icon_bg_color": "#DCFCE7",
      "icon_color": "#16A34A",
      "config": {
        "type": "number",
        "valueKey": "revenue"
      },
      "source": {
        "type": "api",
        "method": "POST",
        "endpoint": "/api/sales/total-revenue"
      }
    },
    "monthly_sales": {
      "title": "Monthly Sales",
      "width": 8,
      "height": 300,
      "config": {
        "type": "bar",
        "categoryKey": "month",
        "valueKey": "amount",
        "seriesName": "Sales"
      },
      "source": {
        "type": "sql",
        "queryid": "sales.monthly_summary"
      }
    }
  }
}
```

> **Note:** Developers only author the raw JSON configuration. The host application handles importing `logiks-dashboard`, passing `endPoints`, `methods`, `components`, and `handleAction`.

---

## Standalone React Usage (Host Integration)

If you are integrating `logiks-dashboard` directly into a custom React host:

```tsx
import LogiksDashboard from "logiks-dashboard";
import "logiks-dashboard/style.css";

export default function App() {
  return (
    <LogiksDashboard
      dashboardJson={dashboardJson}
      methods={{ getTotalRevenue: () => 321000 }}
      components={{ CustomWidget: MyWidget }}
      handleAction={(action) => console.log(action)}
    />
  );
}
```

### Component Props

| Prop | Type | Required | Description |
| :--- | :--- | :---: | :--- |
| `dashboardJson` | `DashboardJson` | **Yes** | The dashboard configuration object. |
| `methods` | `Record<string, Function>` | No | Named functions referenced by `"type": "method"` sources. |
| `components` | `Record<string, ComponentType \| ReactNode>` | No | Custom React components referenced by `"type": "component"` cards. |
| `handleAction` | `(value: string \| Record<string, any>) => void` | No | Callback invoked on card `url` click or header `actions` button click. |
| `layout` | `"simple" \| "carousel"` | No | Layout mode (defaults to `"simple"`). |
| `type` | `"parent" \| "child"` | No | Internal flag for nested dashboards (defaults to `"parent"`). |
| `filters` | `Record<string, any>` | No | Initial/parent filter values passed to child dashboards. |
