---
id: validation
title: Validation
---

# Validation

Validation in Logiks Forms is defined using the `validate` property inside each field, combined with `required: true` when needed. It ensures that user input meets specific rules before submission.

---

## Basic Syntax

```json
"field_name": {
  "label": "Field Label",
  "type": "text",
  "required": true,
  "validate": {
    "rule": true
  }
}
```

---

## Example

```json
"email": {
  "label": "Email",
  "type": "email",
  "required": true,
  "validate": {
    "email": true
  }
}
```

---

# Supported Validation Rules

## 1. Email Validation

```json
"validate": {
  "email": true
}
```

- Ensures valid email format

---

## 2. Numeric & Float Validation

```json
"validate": {
  "numeric": true
}
```

- `numeric` or `number`: Allows only numbers (`Yup.number()`).

---

## 3. Decimal / Float Validation

```json
"validate": {
  "decimal": 2
}
```

- `decimal` or `float`: Allows decimal values; when a number is provided (e.g. `2`), formats/rounds to that many decimal places.

---

## 4. Mobile Validation

```json
"validate": {
  "mobile": true
}
```

- Validates mobile number format

---

## 5. Regex Validation

```json
"validate": {
  "regex": "^[A-Z]+$"
}
```

- Custom validation rule
- Example: only uppercase letters

---

## 6. Alphabet Only

```json
"validate": {
  "alpha": true
}
```

- Only letters allowed

---

## 7. Alphanumeric

```json
"validate": {
  "alphanumeric": true
}
```

- Letters + numbers only

---

## 8. Uppercase Enforcement

```json
"validate": {
  "upper": true
}
```

- Converts or validates uppercase input

---

## 9. Lowercase Enforcement

```json
"validate": {
  "lower": true
}
```

- Converts or validates lowercase input

---

## 10. Length Validation

```json
"validate": {
  "length-min": 3,
  "length-max": 10
}
```

- Minimum and maximum character length

---

## 11. Date, Time & Timesec Validation (Text Fields)

```json
"validate": {
  "date": true
}
```

- `date`: Validates `dd/MM/yyyy` or `dd-MM-yyyy` on text fields. (Note: `type: "date"` uses native `<input type="date">` in `YYYY-MM-DD` format.)
- `time`: Matches `HH:MM` or `HH-MM`.
- `timesec`: Matches `HH:MM:SS`.

---

# Combining Multiple Validations

You can apply multiple rules together:

```json
"validate": {
  "alphanumeric": true,
  "length-min": 5,
  "length-max": 12
}
```

---

# Validation Behavior

- Applied **on input / submit**
- Prevents submission if invalid
- Can be combined with `required: true`

---

# Best Practices

- Use `regex` for custom logic
- Prefer built-in validators where possible
- Always combine with `required` when needed
- Keep validation consistent with backend rules

---

# Example Form Snippet

```json
"username": {
  "label": "Username",
  "type": "text",
  "required": true,
  "validate": {
    "alphanumeric": true,
    "length-min": 5,
    "length-max": 12
  }
}
```

---
