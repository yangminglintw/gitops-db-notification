# Configuration Reference

Complete reference for all configuration files and options.

## Table of Contents

- [Upgrade Plan](#upgrade-plan)
- [Notification Templates](#notification-templates)
- [Default Schedules](#default-schedules)
- [Database Groups](#database-groups)

---

## Upgrade Plan

**Location:** `upgrades/*.yaml`

### Structure

```yaml
apiVersion: gitops.db/v1
kind: UpgradePlan

metadata:
  name: string           # Required
  description: string    # Optional
  labels: object         # Optional

spec:
  version:               # Required
    engine: string
    from: string
    to: string
    doc_url: string      # Optional

  announcement_date: string  # Required, format: YYYY-MM-DD
  schedule: string           # Optional, default: "default"

  waves: []              # Required (or databases/selector)
  databases: []          # Alternative to waves
  selector: object       # Alternative to waves

  extra_channels: []     # Optional
  template_overrides: {} # Optional
```

### metadata

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | Yes | Unique identifier (lowercase, hyphens allowed) |
| `description` | string | No | Human-readable description |
| `labels` | object | No | Key-value pairs for organization |

### spec.version

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `engine` | string | Yes | Database engine: `postgres`, `mysql`, `mariadb` |
| `from` | string | Yes | Source version pattern (e.g., `14.*`, `14.9`) |
| `to` | string | Yes | Target version (e.g., `15.4`) |
| `doc_url` | string | No | Link to upgrade documentation |

### spec.waves

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | Yes | Wave identifier |
| `description` | string | No | Wave description |
| `groups` | array | Yes | List of group names |
| `offset_days` | integer | Yes | Days after announcement_date |

**Example:**

```yaml
waves:
  - name: wave-1
    description: "Low risk databases"
    groups:
      - internal-tools
      - dev-databases
    offset_days: 0

  - name: wave-2
    groups:
      - team-alpha
    offset_days: 7
```

### spec.databases (Alternative to waves)

Directly list databases instead of using groups:

```yaml
databases:
  - name: my-db-test
    env: test
    channel: "#alerts"
    mentions: "@owner"
```

### spec.selector (Alternative to waves)

Select databases by labels:

```yaml
selector:
  matchLabels:
    engine: postgres
    region: us-east-1
```

---

## Notification Templates

**Location:** `config/notification-templates.yaml`

### Structure

```yaml
apiVersion: gitops.db/v1
kind: NotificationTemplates

templates:
  template_name:
    title: string
    body: string      # Supports Markdown and variables
```

### Available Variables

| Variable | Description |
|----------|-------------|
| `{{ database }}` | Database name |
| `{{ env }}` | Environment (test/staging/prod) |
| `{{ mentions }}` | User mentions (e.g., @alice) |
| `{{ channel }}` | Notification channel |
| `{{ from_version }}` | Current database version |
| `{{ to_version }}` | Target upgrade version |
| `{{ force_date }}` | Forced upgrade deadline |
| `{{ self_deploy_deadline }}` | Self-deploy deadline |
| `{{ maintenance_window }}` | Maintenance window time |
| `{{ days_remaining }}` | Days until forced upgrade |
| `{{ doc_url }}` | Documentation URL |
| `{{ days_early }}` | Days completed before deadline |

### Standard Templates

| Template | Purpose |
|----------|---------|
| `announcement` | Initial upgrade announcement |
| `reminder_14d` | 14 days before forced upgrade |
| `reminder_7d` | 7 days before forced upgrade |
| `reminder_1d` | 1 day before forced upgrade |
| `force_upgrade_started` | When forced upgrade begins |
| `upgrade_completed` | When upgrade completes |
| `upgrade_failed` | When upgrade fails |
| `self_upgrade_completed` | When user upgrades early |

---

## Default Schedules

**Location:** `config/default-schedules.yaml`

### Structure

```yaml
apiVersion: gitops.db/v1
kind: DefaultSchedules

environments:
  environment_name:
    self_deploy_days: integer
    notifications: []

global:
  default_maintenance_window: string
  timezone: string
```

### environments

| Field | Type | Description |
|-------|------|-------------|
| `self_deploy_days` | integer | Days allowed for self-deployment |
| `notifications` | array | List of notification rules |

### notifications

| Field | Type | Description |
|-------|------|-------------|
| `template` | string | Template name |
| `timing` | string | When to send |
| `days` | integer | Days before force (if timing is `days_before_force`) |

**Timing options:**

| Value | Description |
|-------|-------------|
| `on_announcement` | When upgrade is announced |
| `days_before_force` | X days before forced upgrade |
| `on_force_upgrade` | When forced upgrade starts |
| `on_completion` | When upgrade completes |

### global

| Field | Type | Description |
|-------|------|-------------|
| `default_maintenance_window` | string | Default window (e.g., `sun:03:00-sun:05:00`) |
| `timezone` | string | Timezone (e.g., `UTC`, `America/New_York`) |

---

## Database Groups

**Location:** `groups/database-groups.yaml`

### Structure

```yaml
apiVersion: gitops.db/v1
kind: DatabaseGroups

groups:
  - name: string
    description: string
    channel: string
    mentions: string
    databases: []
    selector: object
    extra_notifications: []
```

### Group Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | Yes | Group identifier |
| `description` | string | No | Human-readable description |
| `channel` | string | No | Default notification channel |
| `mentions` | string | No | Default user mentions |
| `databases` | array | Yes* | List of database names |
| `selector` | object | Yes* | Label selector |
| `extra_notifications` | array | No | Additional notifications for this group |

*Either `databases` or `selector` is required.

### Wildcard Support

Database names support wildcards:

```yaml
databases:
  - dev-*           # Matches dev-api, dev-worker, etc.
  - team-alpha-*    # Matches team-alpha-db1, team-alpha-db2
```

### Selector Support

Match databases by labels:

```yaml
selector:
  environment: prod
  team: alpha
```

---

## Date Calculation

### Forced Upgrade Date Formula

```
forced_upgrade_date = announcement_date + wave.offset_days + environment.self_deploy_days
```

### Example

- `announcement_date`: 2025-01-15
- `wave.offset_days`: 7
- `environment.self_deploy_days`: 30 (test)

```
forced_upgrade_date = 2025-01-15 + 7 + 30 = 2025-02-21
```

### Timeline Table

| Wave | Offset | Test (30d) | Staging (60d) | Prod (90d) |
|------|--------|------------|---------------|------------|
| wave-1 | 0 | Day 30 | Day 60 | Day 90 |
| wave-2 | 7 | Day 37 | Day 67 | Day 97 |
| wave-3 | 14 | Day 44 | Day 74 | Day 104 |
| wave-4 | 21 | Day 51 | Day 81 | Day 111 |
| wave-5 | 28 | Day 58 | Day 88 | Day 118 |
