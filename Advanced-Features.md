# Advanced Features

Take your detection and parsing to the next level with advanced correlation and expression language features.

## Complex CEL Expressions

The `where` field in rules and filters uses a customized version of the Common Expression Language (CEL). Unlike standard CEL which uses method-call syntax (e.g., `field.contains()`), UTMStack uses **functional overloads** that are safer and handle missing fields automatically.

### 🛠️ Available Overloads

| Category | Function | Description |
| :--- | :--- | :--- |
| **Existence** | `exists("field")` | Checks if a field exists in the log. |
| **Logic** | `safe("field", default)` | Returns the field value or a default if it's missing. |
| **String** | `equals("field", "value")` | Case-sensitive equality check. |
| | `equalsIgnoreCase("field", "value")` | Case-insensitive equality check. |
| | `contains("field", "value")` | True if the field contains the substring. |
| | `startsWith("field", "prefix")` | True if the field starts with the prefix. |
| | `regexMatch("field", "pattern")` | Validates the field against a regular expression. |
| **Network** | `inCIDR("field", "10.0.0.0/8")` | Checks if an IP field is within a CIDR range. |
| **Comparison** | `greaterThan("field", "10")` | Numerical comparison (value as string). |
| | `lessThan("field", "10")` | Numerical comparison (value as string). |
| **Lists** | `oneOf("field", ["a", "b"])` | True if the field value matches any item in the list. |
| | `containsAny("field", ["a", "b"])` | True if the field contains any of the strings in the list. |

### 🚀 Example: Multi-Condition Detection
```yaml
where: >
  exists("origin.ip") && 
  !inCIDR("origin.ip", "10.0.0.0/8") && 
  (startsWith("origin.user", "admin_") || equals("origin.user", "root"))
```

## Nested Correlation (afterEvents)

Rules can correlate across multiple indices and time windows using `afterEvents`.

### Multiple Conditions
You can check for multiple distinct event patterns:
```yaml
afterEvents:
  - indexPattern: "v11-log-*"
    count: 5
    within: "now-1h"
    with:
      - { field: "action", operator: "filter_term", value: "failure" }
  - indexPattern: "v11-log-*"
    count: 1
    within: "now-5m"
    with:
      - { field: "action", operator: "filter_term", value: "success" }
```

### OR Logic in Correlation
Use the `or` field within `afterEvents` to match either of two conditions:
```yaml
afterEvents:
  - indexPattern: "v11-log-*"
    within: "now-12h"
    count: 1
    or:
      - indexPattern: "v11-alert-*"
        within: "now-24h"
        count: 2
```

## Multi-Stage Filter Pipelines

Filters are not limited to a single pass. You can define multiple stages for the same `dataType` to handle complex multi-step parsing:

```yaml
pipeline:
  - dataTypes: [syslog]
    steps:
      - grok: { source: raw, pattern: "%{HEADER} %{MESSAGE}" }
  - dataTypes: [syslog]
    steps:
      - json: { source: MESSAGE }
```

This modular approach allows you to reuse common parsing logic across different log variants.
