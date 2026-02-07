## Rule Definition Reference

Rules are YAML objects that define what constitutes a security threat. They are processed by the **Analysis** engine.

| Field | Type | Description                                                                                                 |
| :--- | :--- |:------------------------------------------------------------------------------------------------------------|
| `id` | `uint32` | Unique ID for the rule.                                                                                     |
| `name` | `string` | Human-readable name (the Alert Title).                                                                      |
| `description` | `string` | Detailed explanation of the threat.                                                                         |
| `category` | `string` | The threat category (e.g., `Malware`, `System Integrity`).                                                  |
| `technique` | `string` | MITRE ATT&CK technique (e.g., `T1059.003`).                                                                 |
| `references` | `[]string` | List of external URLs for additional context.                                                               |
| `dataTypes` | `[]string` | List of event types (e.g., `syslog`, `wineventlog`, `linux`).                                               |
| `adversary` | `string` | Which side of the standard schema represents the attacker (`origin` or `target`). Defaults to `origin`.     |
| `impact` | `object` | Map of `confidentiality`, `integrity`, `availability` (**0-3**).                                            |
| `where` | `string` | **CEL Expression**. The primary trigger condition.                                                          |
| `correlation` | `[]object` | **Correlation logic**. Defines historical searches to perform if `where` is true.                           |
| `deduplicateBy` | `[]string` | **Noise Reduction**. Fields used to suppress repetitive alerts (e.g., Brute Force, DoS). Mutually exclusive with `groupBy`. **Must use mapped fields (`adversary.*`, `target.*`) or prefixed raw fields (`lastEvent.*`).** |
| `groupBy` | `[]string` | **Audit Trail**. Fields used to group related events under a parent alert (e.g., Malware, Exfiltration). Mutually exclusive with `deduplicateBy`. **Must use mapped fields (`adversary.*`, `target.*`) or prefixed raw fields (`lastEvent.*`).** |

---

## 🛠️ Triggers vs. Correlation

### 1. Simple Analysis (Trigger)
If your rule only has a `where` clause, it is a "simple" rule. An alert is generated every time an event matches the condition.
- **Example**: Detect any login from a Restricted User.
  ```yaml
  where: 'equals("origin.user", "admin_backup")'
  ```

### 2. Correlation (`correlation`)
Correlation rules look back in time to find patterns across multiple events. If `where` matches, the engine queries the historical database (OpenSearch).
- **Logic**: The alert is ONLY created if the `count` of found events matches the threshold within the `within` window.
- **indexPattern**: Usually `v11-log-*` for events.
- **with**: Defines the search filters. You can use values from the *triggering* event using `{{.path}}`.

### 3. Guidelines: When to use Correlation?

**Use Simple Triggers (No `afterEvents` - Remove if present) for:**
- **High-fidelity threats** where a single occurrence is critical (e.g., `Malware`, `Ransomware`, `Exploit`, `Intrusion`, `Threat Detection`).
- **Immediate detection** is required.
- Do NOT use correlation if `count` would be 1.

**Use Correlation (`afterEvents` with `count > 1`) for:**
- **Threshold-based threats** where a single event is noise but multiple are suspicious (e.g., `Brute Force`, `DoS`, `Scanning`).
- **Contextual detection** where you need to find a sequence of events (e.g., A followed by B).

---

## 🌩️ Impact and Severity

The **Impact Score** of an alert is calculated as the **maximum value** among its three CIA components (Confidentiality, Integrity, and Availability). This score then determines the alert's **Severity**:

| Impact Score (Max of CIA) | Severity |
| :--- | :--- |
| 0 | Information |
| 1 | Low |
| 2 | Medium |
| 3 | High |

---

## 💡 Advanced Example: Brute Force Success
*Detects a successful login following 5 or more failures from the same IP in the last 12 hours.*

```yaml
- id: 1001
  name: "Brute Force Success"
  description: "A successful login was preceded by multiple failures from the same source IP."
  dataTypes: [syslog, wineventlog, linux]
  adversary: origin
  impact:
    confidentiality: 3
    integrity: 3
    availability: 0
  
  # Trigger: A SUCCESSFUL login
  where: 'equals("action", "login") && equals("actionResult", "success")'

  # Correlation: Find FAILURES from the same address
  correlation:
    - indexPattern: v11-log-*
      within: now-12h
      count: 5
      with:
        - field: origin.ip.keyword
          operator: filter_term
          value: '{{.origin.ip}}' # Use the IP from the success event
        - field: actionResult.keyword
          operator: filter_term
          value: 'failure'

  deduplicateBy: [adversary.ip, adversary.user]
```

### correlation Operators
These operators define how historical searches are performed in OpenSearch:

- `filter_term`: **Exact match**. 
  - Uses an OpenSearch `term` query.
  - Recommended for `keyword`, `ip`, or `numeric` fields.
  - **Do NOT use `.keyword` suffix**. The SDK handles this automatically.
- `filter_match`: **Full-text search**. 
  - Uses an OpenSearch `match` query.
  - Recommended for `text` fields.
- `must_not_term`: **Exclude exact match**. The inverse of `filter_term`.
- `must_not_match`: **Exclude full-text match**. The inverse of `filter_match`.

## 📌 Field Mapping and Prefixing

When defining `deduplicateBy` or `groupBy`, you must use the correct field names from the generated Alert structure, NOT the raw event fields directly.

### 1. Adversary and Target
The engine automatically maps `origin` and `target` from the event to `adversary` and `target` in the Alert, based on the `adversary: origin` (default) or `adversary: target` setting.

- **If `adversary: origin`**:
  - `origin.*` -> `adversary.*`
  - `target.*` -> `target.*`

- **If `adversary: target`**:
  - `origin.*` -> `target.*`
  - `target.*` -> `adversary.*`

**Example**: Instead of `origin.ip`, use `adversary.ip` (or `target.ip`).

### 2. Raw Event Data
For all other fields used in deduplication or grouping (e.g., `log.message`, `event.code`), you must prefix them with `lastEvent.` to access the triggering event data.

- `log.hostId` -> `lastEvent.log.hostId`
- `event.code` -> `lastEvent.event.code`

### 3. Usage Guidelines
- **Noise Reduction (`deduplicateBy`)**: Use for high-volume events (Brute Force, DoS, Scans).
- **Audit Trail (`groupBy`)**: Use for discrete events where every instance matters (Malware, Priv Escalation).
- **NEVER use both**. Choose the one that best fits the detection logic.

For more CEL functions, see the [CEL Overloads Guide](CEL-Overloads).
