---
id: sql
title: SQL References
---

# References

## SQL References

Example 1: simple select all columns

```json
    "source": {
        "type": "sql",
        "table": "table_name",
        "cols": "*",
        "limit": 100
    }
```

Example 2: With other constraints

```json
    "source": {
        "type": "sql",
        "table": "data_camp_location",
        "cols": "data_camp_location.*, company_tbl.title, data_sector.title, data_project_function.title",
        "cols_count": "count(distinct eoffice_files_tbl.id) as count",
        "where": {
            "data_camp_location.blocked": "false"
        },
        "orderby": "data_camp_location.id desc",
        "groupby": "data_camp_location.id",
        "limit": 100
    }
```

```json
    "source": {
        "type": "sql",
        "table": "table_name",
        "cols": "*",
        "limit": 100
    }
```

Example:

```json
    "source": {
        "type": "sql",
        "table": "data_camp_location",
        "cols": "data_camp_location.*, company_tbl.title, data_sector.title, data_project_function.title",
        "cols_count": "count(distinct eoffice_files_tbl.id) as count",
        "join": [
            {
                "type": "left",
                "query": "company_tbl",
                "condition": "data_camp_location.company_code_id = company_tbl.id"
            },
            {
                "type": "left",
                "query": "data_sector",
                "condition": "data_camp_location.sector_id = data_sector.id"
            },
            {
                "type": "left",
                "query": "data_project_function",
                "condition": "data_camp_location.project_id = data_project_function.id"
            },
            {
                "type": "INNER",
                "query": "data_datahub_matrix",
                "condition": "FIND_IN_SET(data_camp_location.project_id, data_datahub_matrix.project_function_ids)"
            }
        ],
        "where": {
            "data_camp_location.blocked": "false",
            "data_datahub_matrix.userid": "#SESS_USER_ID#"
        },
        "orderby": "data_camp_location.id desc",
        "groupby": "data_camp_location.id",
        "limit": 1000
    }
```

Example: This is used in form field to populate the drop down, this is another example of sql reference

```json
"to_check": {
    "label": "Scope Rules/Permission (Policies)",
    "group": "Admin",
    "type": "dataSelectorFromTable",
    "table": "lgks_rolemodel",
    "columns": "CONCAT ('policy:', policystr) as value, policystr as title",
    "where": {
        "blocked": "false",
        "policystr IS NOT NULL": "RAW"
    },
    "groupby": "policystr",
    "multiple": true
},
```

This exact pattern—including `join[].type`, `join[].query`, `join[].condition`, `where`, `orderby`, `groupby`, and `limit`—is documented in the reference. ([Openlogiks][1])

---

# 1. `type`

```json
{
  "type": "sql"
}
```

The SQL source is identified with:

```json
"type": "sql"
```

Documented in the examples. ([Openlogiks][1])

---

# 2. `table`

```json
{
  "table": "data_camp_location"
}
```

This is the primary table/query being used.

Example from the documentation:

```json
"table": "data_camp_location"
```

([Openlogiks][1])

---

# 3. `cols`

This specifies the columns to retrieve.

### All columns

```json
{
  "cols": "*"
}
```

### Specific columns

```json
{
  "cols": "data_camp_location.*, company_tbl.title, data_sector.title, data_project_function.title"
}
```

The documentation uses a **string**, not an array. ([Openlogiks][1])

So for the developer, use:

```json
"cols": "id, name, status"
```

rather than:

```json
"fields": ["id", "name", "status"]
```

if you want to follow the actual Logiks SQL reference.

---

# 4. `cols_count`

The documentation also supports:

```json
"cols_count": "count(distinct eoffice_files_tbl.id) as count"
```

So a complete example can contain:

```json
{
  "cols": "data_camp_location.*",
  "cols_count": "count(distinct eoffice_files_tbl.id) as count"
}
```

This is explicitly present in the reference. ([Openlogiks][1])

---

# 5. `join`

`join` is an **array**.

Each JOIN contains:

```json
{
  "type": "left",
  "query": "company_tbl",
  "condition": "data_camp_location.company_code_id = company_tbl.id"
}
```

The documented properties of each JOIN object are:

```text
type
query
condition
```

The documentation demonstrates both `left` and `INNER` joins. ([Openlogiks][1])

### LEFT JOIN

```json
{
  "type": "left",
  "query": "company_tbl",
  "condition": "data_camp_location.company_code_id = company_tbl.id"
}
```

### INNER JOIN

```json
{
  "type": "INNER",
  "query": "data_datahub_matrix",
  "condition": "FIND_IN_SET(data_camp_location.project_id, data_datahub_matrix.project_function_ids)"
}
```

Notice that `condition` is a **raw SQL string**. This is important for the developer.

For example, the documented source actually supports a condition such as:

```json
"condition": "FIND_IN_SET(data_camp_location.project_id, data_datahub_matrix.project_function_ids)"
```

([Openlogiks][1])

---

# 6. `where`

The documented format is an object:

```json
"where": {
  "data_camp_location.blocked": "false",
  "data_datahub_matrix.userid": "#SESS_USER_ID#"
}
```

So:

```json
"where": {
  "column1": "value1",
  "column2": "value2"
}
```

The documentation also demonstrates a special `RAW` value:

```json
"where": {
  "blocked": "false",
  "policystr IS NOT NULL": "RAW"
}
```

This is significant because it shows that the key itself can contain SQL and `"RAW"` tells the system to treat it as raw SQL rather than a normal equality condition. ([Openlogiks][1])

---

# 7. Session variables / placeholders

The SQL reference demonstrates:

```json
"data_datahub_matrix.userid": "#SESS_USER_ID#"
```

So Logiks SQL supports the `#...#` placeholder mechanism shown in the documentation.

Example:

```json
"where": {
  "userid": "#SESS_USER_ID#"
}
```

([Openlogiks][1])

---

# 8. `orderby`

The documented property is:

```json
"orderby": "data_camp_location.id desc"
```

Notice the spelling:

```text
orderby
```

not:

```text
orderBy
```

And it is a **string**, not an array.

Example:

```json
"orderby": "data_camp_location.id desc"
```

([Openlogiks][1])

---

# 9. `groupby`

Similarly:

```json
"groupby": "data_camp_location.id"
```

It is a string.

([Openlogiks][1])

---

# 10. `limit`

Example:

```json
"limit": 100
```

or:

```json
"limit": 1000
```

The documentation demonstrates both. ([Openlogiks][1])

---

# Developer cheat sheet

I would give the new developer this:

```text
SQL Source
│
├── type
│   └── "sql"
│
├── table
│   └── Main table/query
│
├── cols
│   └── Columns to select
│
├── cols_count
│   └── Count expression
│
├── join[]
│   ├── type
│   ├── query
│   └── condition
│
├── where
│   └── Column/value conditions
│
├── orderby
│   └── ORDER BY expression
│
├── groupby
│   └── GROUP BY expression
│
└── limit
    └── Maximum records
```

### Canonical template

```json
{
  "source": {
    "type": "sql",
    "table": "TABLE_NAME",
    "cols": "COLUMN_LIST",
    "cols_count": "COUNT_EXPRESSION",

    "join": [
      {
        "type": "left",
        "query": "JOIN_TABLE",
        "condition": "JOIN_CONDITION"
      }
    ],

    "where": {
      "COLUMN_NAME": "VALUE"
    },

    "orderby": "COLUMN_NAME desc",

    "groupby": "COLUMN_NAME",

    "limit": 100
  }
}
```

### One important distinction

There are **two related examples** in the documentation:

The normal SQL report source uses:

```json
{
  "source": {
    "type": "sql",
    "table": "...",
    "cols": "...",
    "cols_count": "...",
    "join": [],
    "where": {},
    "orderby": "...",
    "groupby": "...",
    "limit": 100
  }
}
```

while the form `dataSelectorFromTable` example uses:

```json
{
  "to_check": {
    "label": "...",
    "group": "...",
    "type": "dataSelectorFromTable",
    "table": "...",
    "columns": "...",
    "where": {},
    "groupby": "...",
    "multiple": true
  }
}
```
