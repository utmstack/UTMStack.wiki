# Advanced Features

Take your detection and parsing to the next level with advanced correlation and expression language features.

## CEL Expressions

The `where` field in rules and filters uses a customized version of the Common Expression Language (CEL). You can find the full list of available functional overloads in the [CEL Overloads](CEL-Overloads) page.

### Example: Multi-Condition Detection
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
      - grok:
          source: raw
          patterns:
            - fieldName: log.message
              pattern: '{{.greedy}}'
  - dataTypes: [syslog]
    steps:
      - json:
          source: log.message
```

This modular approach allows you to reuse common parsing logic across different log variants.
