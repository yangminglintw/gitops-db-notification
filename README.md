# GitOps Database Notification

A GitOps-based configuration framework for managing database upgrade notifications via ChatOps (Slack, Microsoft Teams, etc.).

## Overview

This project provides a declarative approach to managing database upgrade notification campaigns. Define your upgrade schedules and notification policies in YAML files, and let your ChatOps bot handle the rest.

### Key Features

- **GitOps-driven**: All configurations stored in Git for version control and audit trail
- **Environment-aware**: Support for test/staging/production with different timelines
- **Flexible scheduling**: Self-deploy periods with automatic forced upgrade deadlines
- **Group-based targeting**: Organize databases by teams, waves, or custom criteria
- **Template-based messages**: Reusable notification templates with variable substitution

## Quick Start

### 1. Clone this repository

```bash
git clone https://github.com/YOUR_ORG/gitops-db-notification.git
cd gitops-db-notification
```

### 2. Create your first upgrade plan

Copy the template and customize:

```bash
cp upgrades/_template.yaml upgrades/my-upgrade.yaml
```

### 3. Define your database groups

Edit `groups/database-groups.yaml` to define your teams and databases.

### 4. Configure your ChatBot

Point your ChatOps bot to watch this repository and process the YAML configurations.

## Project Structure

```
gitops-db-notification/
├── README.md                           # This file
├── config/
│   ├── notification-templates.yaml     # Notification message templates
│   └── default-schedules.yaml          # Default notification schedules
├── groups/
│   └── database-groups.yaml            # Database group definitions
├── upgrades/
│   ├── _template.yaml                  # Template for new upgrade plans
│   └── example-upgrade.yaml            # Example upgrade plan
├── schemas/
│   └── upgrade-plan-schema.json        # JSON Schema for validation
└── docs/
    ├── getting-started.md              # Setup guide
    ├── config-reference.md             # Configuration reference
    └── notification-flow.md            # Notification workflow
```

## Configuration Overview

### Notification Templates

Define reusable message templates in `config/notification-templates.yaml`:

```yaml
templates:
  announcement:
    title: "Database Upgrade Announcement"
    body: |
      {{ mentions }}

      Your database {{ database }} ({{ env }}) will be upgraded.
      Deadline: {{ force_date }}
```

### Environment Schedules

Configure per-environment timelines in `config/default-schedules.yaml`:

```yaml
environments:
  test:
    self_deploy_days: 30    # 30 days to self-upgrade
  staging:
    self_deploy_days: 60    # 60 days to self-upgrade
  prod:
    self_deploy_days: 90    # 90 days to self-upgrade
```

### Upgrade Plans

Create upgrade campaigns in the `upgrades/` directory:

```yaml
kind: UpgradePlan
metadata:
  name: postgres-15-upgrade

spec:
  version:
    engine: postgres
    from: "14.*"
    to: "15.4"

  announcement_date: "2025-01-15"

  waves:
    - name: wave-1
      groups: [team-alpha]
      offset_days: 0
```

## Documentation

- [Getting Started](docs/getting-started.md) - Detailed setup instructions
- [Configuration Reference](docs/config-reference.md) - All configuration options
- [Notification Flow](docs/notification-flow.md) - How notifications work

## Workflow

```
┌──────────────────┐         ┌──────────────────┐         ┌─────────────┐
│     GitOps       │         │     ChatBot      │         │    Users    │
│  (Config Files)  │────────▶│   (Processor)    │────────▶│  (Slack)    │
└──────────────────┘         └──────────────────┘         └─────────────┘
```

1. Platform team commits upgrade config to Git
2. ChatBot detects changes and loads configuration
3. ChatBot schedules notifications based on config
4. Users receive notifications at specified times

## License

MIT License - See [LICENSE](LICENSE) for details.
