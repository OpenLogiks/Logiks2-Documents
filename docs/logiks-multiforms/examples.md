---
id: examples
title: Examples
---

# Complete Examples

## 1. Cascading API & SQL Multiform (Pure JSON)

This example demonstrates a bulk-entry form with `api` and `sql` sources, `ajaxchain` cascading dropdowns, `parameter` mapping, `autocomplete`, `onChange` calculation, file uploads, and hidden `geolocation`.

```json
{
  "title": "Training Batch Entry",
  "module_refid": "quality.quality_training",
  "source": {
    "type": "sql",
    "dbopsid": "forms%40quality.quality_training%40"
  },
  "forcefill": {
    "guid": "#SESS_GUID#",
    "company_id": "#SESS_COMP_ID#"
  },
  "gotolink": "infoview/quality.quality_training/{hashid}",
  "submit_msg": "Training records saved successfully",
  "button_labels": [
    {
      "type": "add",
      "label": "Add Row",
      "class": "bg-slate-700 text-white",
      "icon": "fa fa-plus"
    },
    {
      "type": "submit",
      "label": "Save All",
      "class": "bg-purple-600 text-white",
      "icon": "fa fa-save"
    }
  ],
  "fields": {
    "company_code_id": {
      "label": "Company / SPV",
      "type": "select",
      "parameter": "company_id",
      "required": true,
      "no-option": "Select Company / SPV",
      "source": {
        "type": "api",
        "method": "post",
        "endpoint": "/api/services/eofficeGlobal/get_company"
      },
      "ajaxchain": [
        {
          "target": "sector_id",
          "src": {
            "type": "api",
            "method": "post",
            "endpoint": "/api/services/eofficeGlobal/get_sector"
          }
        }
      ],
      "options": []
    },
    "sector_id": {
      "label": "Sector",
      "type": "select",
      "required": true,
      "no-option": "Select Sector",
      "parameter": {
        "sector_id": "sector_id",
        "company_id": "company_code_id"
      },
      "ajaxchain": [
        {
          "target": "project_function_id",
          "src": {
            "type": "api",
            "method": "post",
            "endpoint": "/api/services/eofficeGlobal/get_project_function?module=quality&type=project"
          }
        }
      ],
      "options": []
    },
    "project_function_id": {
      "label": "Project",
      "type": "select",
      "required": true,
      "no-option": "Select Project",
      "options": []
    },
    "training_date": {
      "label": "Training Date",
      "type": "date",
      "max": "today",
      "required": true
    },
    "training_conducted_by": {
      "label": "Conducted By",
      "type": "autocomplete",
      "required": true,
      "queryid": "forms%40quality.quality_training%40users"
    },
    "training_duration_min": {
      "label": "Duration (Min)",
      "type": "number",
      "min": 1,
      "onChange": "calculateManHours",
      "required": true
    },
    "participant_count": {
      "label": "Participants",
      "type": "number",
      "min": 1,
      "onChange": "calculateManHours",
      "required": true
    },
    "training_man_hours": {
      "label": "Man Hours",
      "type": "number",
      "disabled": true
    },
    "training_photograph": {
      "label": "Photos",
      "type": "file",
      "multiple": true,
      "accept": "image/*"
    },
    "geolocation": {
      "label": "Geolocation",
      "type": "geolocation",
      "hidden": true
    }
  }
}
```

---

## 2. Method-Driven Multiform

When data and option lists come from host application `methods`:

```json
{
  "title": "Inventory Adjustments",
  "source": {
    "type": "method",
    "method": "loadInventoryAdjustments"
  },
  "fields": {
    "sku": {
      "label": "SKU",
      "type": "text",
      "required": true,
      "validate": {
        "alphanumeric": true,
        "upper": true
      }
    },
    "reason": {
      "label": "Reason",
      "type": "dataMethod",
      "method": "getAdjustmentReasons",
      "required": true
    },
    "quantity_delta": {
      "label": "Qty Change",
      "type": "number",
      "required": true
    },
    "tags": {
      "label": "Tags",
      "type": "tags"
    }
  }
}
```
