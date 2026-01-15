# Notification Flow

This document explains how notifications are processed and delivered.

## High-Level Architecture

```
┌──────────────────┐         ┌──────────────────┐         ┌─────────────┐
│     GitOps       │         │     ChatBot      │         │    Users    │
│  (Config Files)  │────────▶│   (Processor)    │────────▶│  (Slack)    │
└──────────────────┘         └──────────────────┘         └─────────────┘
                                     │
                                     │
                              ┌──────▼──────┐
                              │  Scheduler  │
                              │  (CronJob)  │
                              └─────────────┘
```

## Workflow Steps

### 1. Configuration Change Detection

```
┌─────────────────────────────────────────────────────────────────┐
│ Git Repository                                                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  upgrades/                                                      │
│  ├── postgres-15-upgrade.yaml  ← New file committed            │
│  └── ...                                                        │
│                                                                 │
│  [Webhook triggers on push]                                     │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ ChatBot: Config Watcher                                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. Detect file change                                          │
│  2. Parse YAML                                                  │
│  3. Validate against schema                                     │
│  4. Load database groups                                        │
│  5. Calculate notification schedule                             │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 2. Schedule Calculation

For each database in the upgrade plan:

```
┌─────────────────────────────────────────────────────────────────┐
│ Schedule Calculator                                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Input:                                                         │
│    announcement_date = 2025-01-15                               │
│    wave.offset_days = 7                                         │
│    env.self_deploy_days = 30 (test)                            │
│                                                                 │
│  Output:                                                        │
│    force_date = 2025-01-15 + 7 + 30 = 2025-02-21               │
│                                                                 │
│  Notifications:                                                 │
│    - 2025-01-22: announcement (announcement_date + offset)      │
│    - 2025-02-14: reminder_7d (force_date - 7)                   │
│    - 2025-02-20: reminder_1d (force_date - 1)                   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 3. Notification Delivery

```
┌─────────────────────────────────────────────────────────────────┐
│ Scheduler (Daily CronJob)                                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  For today = 2025-02-14:                                        │
│                                                                 │
│  Query: SELECT * FROM notifications WHERE send_date = today     │
│                                                                 │
│  Results:                                                       │
│  ┌────────────────┬─────────────┬──────────────┬────────────┐  │
│  │ database       │ channel     │ template     │ mentions   │  │
│  ├────────────────┼─────────────┼──────────────┼────────────┤  │
│  │ alpha-api-test │ #team-alpha │ reminder_7d  │ @alice     │  │
│  │ beta-db-test   │ #team-beta  │ reminder_7d  │ @bob       │  │
│  └────────────────┴─────────────┴──────────────┴────────────┘  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ Message Renderer                                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Template: reminder_7d                                          │
│  Variables: { database: "alpha-api-test", mentions: "@alice" }  │
│                                                                 │
│  Output:                                                        │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ @alice                                                   │   │
│  │                                                          │   │
│  │ alpha-api-test (test)                                    │   │
│  │ Forced upgrade: 2025-02-21                              │   │
│  │ Remaining: 7 days                                        │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ Slack/Teams API                                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  POST /api/chat.postMessage                                     │
│  {                                                              │
│    "channel": "#team-alpha",                                    │
│    "text": "...",                                               │
│    "blocks": [...]                                              │
│  }                                                              │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## Timeline Visualization

```
Announcement Date: 2025-01-15
Wave-1 Offset: 0 days

TEST ENVIRONMENT (30 days)
────────────────────────────────────────────────────────────────────
Jan 15         Jan 22         Feb 7          Feb 14        Feb 15
  │              │              │               │             │
  ▼              │              │               │             ▼
 📢             │              │               │            🔒
Announce        │              │               │         Force
                │              ▼               ▼         Upgrade
                │           7 days          1 day
                │           before          before
                │              │               │
                └──────────────┴───────────────┘
                     Self-deploy period

STAGING ENVIRONMENT (60 days)
────────────────────────────────────────────────────────────────────
Jan 15                    Feb 28      Mar 8         Mar 15     Mar 16
  │                         │           │             │           │
  ▼                         │           │             │           ▼
 📢                        │           │             │          🔒
Announce                   │           ▼             ▼       Force
                           │        7 days        1 day      Upgrade
                           │        before        before
                           │           │             │
                           └───────────┴─────────────┘
                              Self-deploy period

PRODUCTION ENVIRONMENT (90 days)
────────────────────────────────────────────────────────────────────
Jan 15                              Mar 31    Apr 7      Apr 14   Apr 15
  │                                    │        │           │        │
  ▼                                    │        │           │        ▼
 📢                                   │        │           │       🔒
Announce                              │        ▼           ▼    Force
                                      │     7 days      1 day   Upgrade
                                      │     before      before
                                      │        │           │
                                      └────────┴───────────┘
                                         Self-deploy period
```

## Multi-Wave Example

```
Announcement: 2025-01-15

                    TEST             STAGING           PROD
                   (30 days)        (60 days)        (90 days)
                      │                 │                │
Wave 1 (offset: 0)    │                 │                │
  └─ Force date:   Feb 14           Mar 16           Apr 15
                      │                 │                │
Wave 2 (offset: 7)    │                 │                │
  └─ Force date:   Feb 21           Mar 23           Apr 22
                      │                 │                │
Wave 3 (offset: 14)   │                 │                │
  └─ Force date:   Feb 28           Mar 30           Apr 29
                      │                 │                │
Wave 4 (offset: 21)   │                 │                │
  └─ Force date:   Mar 7            Apr 6            May 6
                      │                 │                │
Wave 5 (offset: 28)   │                 │                │
  └─ Force date:   Mar 14           Apr 13           May 13
```

## Notification Types

| Type | Trigger | Purpose |
|------|---------|---------|
| `announcement` | Campaign start | Initial notice |
| `reminder_14d` | 14 days before force | Early reminder |
| `reminder_7d` | 7 days before force | Mid reminder |
| `reminder_1d` | 1 day before force | Final warning |
| `force_upgrade_started` | Upgrade begins | Status update |
| `upgrade_completed` | Upgrade succeeds | Confirmation |
| `upgrade_failed` | Upgrade fails | Alert |

## Error Handling

```
┌─────────────────────────────────────────────────────────────────┐
│ Error Scenarios                                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│ 1. Invalid YAML syntax                                          │
│    → Log error, skip file, notify platform team                │
│                                                                 │
│ 2. Unknown group reference                                      │
│    → Log warning, skip group, continue with others             │
│                                                                 │
│ 3. Slack API failure                                            │
│    → Retry with exponential backoff (3 attempts)               │
│    → If all fail, log error and notify platform team           │
│                                                                 │
│ 4. Database already upgraded                                    │
│    → Skip remaining notifications for that database            │
│    → Send self_upgrade_completed notification                  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## Future Enhancements

| Feature | Description | Status |
|---------|-------------|--------|
| Auto-detect self-upgrade | Cancel notifications when user upgrades early | Planned |
| Upgrade progress tracking | Real-time status updates during upgrade | Planned |
| Interactive responses | Allow users to snooze or reschedule via Slack | Planned |
| Metrics dashboard | Track upgrade completion rates | Planned |
