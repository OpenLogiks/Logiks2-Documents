---
id: dynamic-behaviors
title: Dynamic Behaviors
---

# Dynamic Behaviors

## Field Dependency

```json id="depends-on"
"dependsOn": "country"
```

---

## Ajax Chain

`ajaxchain` refreshes one or more target fields when the controlling field changes. It accepts either a **single object** `{ "target": "...", "src": { ... } }` or an **array of objects** `[{ "target": "...", "src": { ... } }]`. `src` supports API (`type: "api"`), inline SQL (`table`/`columns`/`where`), or `queryid`.

```json id="ajax-chain"
"ajaxchain": {
  "target": "state_id",
  "src": {
    "type": "api",
    "method": "GET",
    "endpoint": "/states"
  }
}
```

---

## Multi-step Chain

Here is an example of multi-step chain, where a selection in one field will populate another field and so on.
The company_code_id will populate sector_id and sector_id will populate project_id, The chaining will continue till the last field and the chain will be terminated when `ajaxchain` is not defined.

The `parameter` is passed as a parameter to the api endpoint in the `ajaxchain`. Here for example `"parameter": "company_id"` will be passed as payload to the api endpoint `/api/services/eofficeGlobal/get_sector`. In `company_code_id` the `ajaxchain` is defined, and tell to populate `sector_id` field, which is specified in `target`.
Same goes for `sector_id` and `project_id`.

```json id="multi-chain"
{
  "company_code_id": {
    "label": "Company/ SPV",
    "type": "select",
    "parameter": "company_id",
    "required": true,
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
    "no-option": "Select Company/ SPV",
    "width": 4
  },
  "sector_id": {
    "label": "Sector",
    "no-option": "Select Sector",
    "type": "select",
    "parameter": {
      "sector_id": "sector_id",
      "company_id": "company_code_id"
    },
    "ajaxchain": [
      {
        "target": "project_id",
        "src": {
          "type": "api",
          "method": "post",
          "endpoint": "/api/services/eofficeGlobal/get_project_function"
        }
      }
    ],
    "required": true,
    "width": 4
  },
  "project_id": {
    "label": "Project Function",
    "type": "select",
    "required": true,
    "width": 4,
    "no-option": "Select Project Function"
  }
}
```

---

## Autocomplete Mapping

This is an example of how an `autocomplete` object can auto-populate one or more comma-separated `target` fields (e.g. `"org_id"` or `"org_id,email"`) whenever the parent field (`profile_id`) changes.
The `src` in the `autocomplete` object can refer to SQL (`table`/`columns`/`where` or `queryid`) or API (`type: "api"`).

Example 1 where sql is used

```json
"src":{
  "table": "profiletbl",
  "columns": "profiletbl.organization as org_id",
  "where": {
      "profiletbl.id": "#refid#"
  }
}
```

Example 2 where api is used

```json
"src": {
  "type": "api",
  "endpoint": "/api/services/eofficeGlobal/get_organization",
  "parameter": { "company_id": "company_code_id" }
}
```

Parameter can be string or object. If string, which will be the `key` value form the `fields` object, then the parameter will be passed as `key`:`value` implicitly. If object, then the object will be passed as `custom_key`:`field's key` explicitly. The object is used when multiple parameters are required.

```json id="autocomplete-map"
"profile_id": {
			"label": "Contact Info",
			"group": "Info",
			"type": "dataSelectorFromTable",
			"table": "profiletbl",
			"columns": "full_name as title,id as value",
			"where":{
			  "(type !='employee')":"RAW",
			  "blocked":"false",
			  "length(full_name)>0":"RAW"
			},
			"orderBy":"full_name asc",
			"no-option": "Select Dealer",
			"required": true,
			"search": true,
			"autocomplete":{
				"target":"org_id",
				"src":{
					"table": "profiletbl",
					"columns": "profiletbl.organization as org_id",
					"where": {
					   	"profiletbl.id": "#refid#"
					}
				}
			}
		},
```

---
