# Tutorial: ARUSTEX

ARUSTEX is a Linux-native, model-assisted *record review* tool built around a background **daemon** and a terminal interface. Operators import records into PostgreSQL, create review tasks, and let bounded workflow agents inspect records through a closed set of **policy-checked operations**. Model-generated findings and proposed changes always remain **pending until an operator approves them**, and task completion produces deterministic reports with **provenance labels** plus optional Telegram status notifications.

```mermaid
flowchart TD
    A1["Domain Model and Provenance"]
    A2["Graphs and Review Coverage"]
    A3["PostgreSQL Store and Repositories"]
    A4["Durable Events and Live Sync"]
    A5["Daemon, IPC Server and Services"]
    A6["Configuration and Secret References"]
    A7["Operation Registry and Capability Policy"]
    A8["Agent Session Loop"]
    A9["Model Provider Adapters and Router"]
    A10["Scheduler and Leased Work Queue"]
    A11["Findings, Approvals and Operator Review"]
    A12["Record Ingestion and Redaction"]
    A13["Reports and Telegram Notifications"]
    A14["TUI State Machine and Sanitized Rendering"]
    A14 -- "Sends IPC requests and rece..." --> A5
    A5 -- "Reads and writes domain data" --> A3
    A5 -- "Loads configuration and sec..." --> A6
    A5 -- "Builds provider router" --> A9
    A5 -- "Starts scheduler" --> A10
    A5 -- "Applies operator decisions" --> A11
    A3 -- "Persists and broadcasts dur..." --> A4
    A5 -- "Replays and streams events" --> A4
    A13 -- "Subscribes to approval events" --> A4
    A13 -- "Reads data and queues notif..." --> A3
    A10 -- "Triggers report and notific..." --> A13
    A10 -- "Runs agent sessions" --> A8
    A10 -- "Leases work and updates tasks" --> A3
    A10 -- "Records reviewer verdicts" --> A11
    A8 -- "Calls model providers" --> A9
    A8 -- "Invokes policy-checked oper..." --> A7
    A8 -- "Stores transcripts and chec..." --> A3
    A7 -- "Creates findings and approv..." --> A11
    A7 -- "Validates exploration graph" --> A2
    A3 -- "Loads graph snapshots" --> A2
    A12 -- "Ingests and stores records" --> A3
    A12 -- "Validates and redacts recor..." --> A1
```

## Chapters

1. [Domain Model and Provenance](01_domain_model_and_provenance.md)
2. [TUI State Machine and Sanitized Rendering](02_tui_state_machine_and_sanitized_rendering.md)
3. [Daemon, IPC Server and Services](03_daemon_ipc_server_and_services.md)
4. [Record Ingestion and Redaction](04_record_ingestion_and_redaction.md)
5. [Findings, Approvals and Operator Review](05_findings_approvals_and_operator_review.md)
6. [Graphs and Review Coverage](06_graphs_and_review_coverage.md)
7. [Reports and Telegram Notifications](07_reports_and_telegram_notifications.md)
8. [PostgreSQL Store and Repositories](08_postgresql_store_and_repositories.md)
9. [Durable Events and Live Sync](09_durable_events_and_live_sync.md)
10. [Configuration and Secret References](10_configuration_and_secret_references.md)
11. [Scheduler and Leased Work Queue](11_scheduler_and_leased_work_queue.md)
12. [Agent Session Loop](12_agent_session_loop.md)
13. [Operation Registry and Capability Policy](13_operation_registry_and_capability_policy.md)
14. [Model Provider Adapters and Router](14_model_provider_adapters_and_router.md)


