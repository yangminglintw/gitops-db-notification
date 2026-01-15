# Getting Started

This guide walks you through setting up and creating your first database upgrade notification campaign.

## Prerequisites

- A ChatOps bot that can read Git repositories and send Slack/Teams messages
- Git repository access
- Understanding of your database inventory

## Step 1: Fork or Clone

```bash
# Clone the repository
git clone https://github.com/YOUR_ORG/gitops-db-notification.git
cd gitops-db-notification
```

## Step 2: Define Your Database Groups

Edit `groups/database-groups.yaml` to reflect your organization's structure.

### Example: Team-based grouping

```yaml
groups:
  - name: team-backend
    description: "Backend team databases"
    channel: "#backend-alerts"
    mentions: "@backend-lead"
    databases:
      - backend-api-test
      - backend-api-staging
      - backend-api-prod
```

### Example: Wave-based grouping for batch upgrades

```yaml
groups:
  - name: wave-1
    description: "First batch - low risk"
    databases:
      - dev-*            # Wildcard support
      - internal-*
```

## Step 3: Customize Notification Templates

Review and customize `config/notification-templates.yaml`:

```yaml
templates:
  announcement:
    title: "Database Upgrade Notice"
    body: |
      {{ mentions }}

      Your database {{ database }} needs to be upgraded.
      Deadline: {{ force_date }}
```

### Available Variables

| Variable | Description |
|----------|-------------|
| `{{ database }}` | Database name |
| `{{ env }}` | Environment (test/staging/prod) |
| `{{ mentions }}` | User mentions |
| `{{ from_version }}` | Current version |
| `{{ to_version }}` | Target version |
| `{{ force_date }}` | Forced upgrade deadline |

## Step 4: Set Environment Schedules

Review `config/default-schedules.yaml`:

```yaml
environments:
  test:
    self_deploy_days: 30    # 30 days for test
  staging:
    self_deploy_days: 60    # 60 days for staging
  prod:
    self_deploy_days: 90    # 90 days for production
```

## Step 5: Create Your First Upgrade Plan

Copy the template:

```bash
cp upgrades/_template.yaml upgrades/my-upgrade.yaml
```

Edit `upgrades/my-upgrade.yaml`:

```yaml
apiVersion: gitops.db/v1
kind: UpgradePlan

metadata:
  name: postgres-15-upgrade

spec:
  version:
    engine: postgres
    from: "14.*"
    to: "15.4"
    doc_url: "https://wiki.example.com/pg15"

  announcement_date: "2025-01-15"
  schedule: default

  waves:
    - name: wave-1
      groups:
        - wave-1
      offset_days: 0

    - name: wave-2
      groups:
        - team-backend
      offset_days: 7
```

## Step 6: Validate Configuration

Use the JSON Schema to validate your configuration:

```bash
# Using ajv-cli
npx ajv validate -s schemas/upgrade-plan-schema.json -d upgrades/my-upgrade.yaml

# Using Python jsonschema
python -c "
import yaml
import jsonschema

with open('schemas/upgrade-plan-schema.json') as f:
    schema = yaml.safe_load(f)
with open('upgrades/my-upgrade.yaml') as f:
    data = yaml.safe_load(f)
jsonschema.validate(data, schema)
print('Valid!')
"
```

## Step 7: Commit and Push

```bash
git add upgrades/my-upgrade.yaml
git commit -m "feat: Add PostgreSQL 15 upgrade plan"
git push origin main
```

## Step 8: ChatBot Integration

Configure your ChatOps bot to:

1. Watch this Git repository for changes
2. Parse YAML files in `upgrades/` directory
3. Calculate notification dates based on:
   - `announcement_date`
   - `offset_days` per wave
   - `self_deploy_days` per environment
4. Send notifications to specified channels

### Example notification schedule calculation

For announcement date `2025-01-15`, wave-1 with `offset_days: 0`:

| Environment | Self-deploy Days | Forced Upgrade Date |
|-------------|------------------|---------------------|
| test | 30 | 2025-02-14 |
| staging | 60 | 2025-03-16 |
| prod | 90 | 2025-04-15 |

## Next Steps

- Read [Configuration Reference](config-reference.md) for all available options
- See [Notification Flow](notification-flow.md) for workflow diagrams
- Check the [example upgrade](../upgrades/example-upgrade.yaml) for a complete example
