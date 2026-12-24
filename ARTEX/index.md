# Tutorial: ARTEX

ARTEX is an AI-driven autonomous penetration-testing platform built around a **dual-graph knowledge model**: a shared global asset graph and per-task exploration graphs connected by anchors. It runs an event-driven *planner-worker loop* where planner agents create intents, worker agents execute them, and writes back facts, assets, and findings. Around that core it adds **tool assembly and deferred gating**, **LLM routing and failover**, **safety interception and review**, **traffic recording with immutable evidence**, **finding reporting and retesting**, **cold-node compaction**, **task scope and source inheritance**, **chat and side questions**, **task archiving and deletion**, **notification delivery**, and **custom agents with prompts and triggers**.

```mermaid
flowchart TD
    A1["Dual-Graph Knowledge Model"]
    A2["Task Orchestration Engine"]
    A3["Agent Roles and ToolSet"]
    A4["Tool Assembly, Catalog, and Deferred Gating"]
    A5["LLM Provider, Routing, and Failover"]
    A6["Session Capture, Trace, and Cancellation"]
    A7["Safety Interception and Review"]
    A8["Traffic Recording and Evidence Binding"]
    A9["Finding Workflow, Reporting, and Retesting"]
    A10["Cold-Node Compaction and Digests"]
    A11["Task Scope, Coverage, and Source Inheritance"]
    A12["Chat Conversations and Side Questions"]
    A13["Task Archiving, Restoration, and Deletion"]
    A14["Notification Delivery and Filtering"]
    A15["Custom Agents, Prompts, and Triggers"]
    A2 -- "Runs tasks over graphs" --> A1
    A2 -- "Resolves task LLM failover" --> A5
    A2 -- "Cancels and captures runs" --> A6
    A2 -- "Triggers compaction per round" --> A10
    A2 -- "Honors deletion barriers" --> A13
    A3 -- "Reads and writes dual graph" --> A1
    A3 -- "Requests tool assembly" --> A4
    A3 -- "Executed under run capture" --> A6
    A3 -- "Gated by safety interception" --> A7
    A3 -- "Queries captured traffic" --> A8
    A3 -- "Reports and retests findings" --> A9
    A3 -- "Manages task scope and cove..." --> A11
    A4 -- "Assembles agent toolset" --> A3
    A4 -- "Injects traffic tools" --> A8
    A5 -- "Provides LLM provider" --> A3
    A6 -- "Captures approval trace" --> A7
    A7 -- "Uses fallback judge LLM" --> A5
    A8 -- "Binds immutable evidence" --> A9
    A9 -- "Emits notification events" --> A14
    A9 -- "Exposes inherited findings ..." --> A11
    A9 -- "Launches retest conversation" --> A12
    A9 -- "Archives findings and evidence" --> A13
    A9 -- "Triggers reporter and retes..." --> A15
    A10 -- "Writes digest nodes and cov..." --> A1
    A11 -- "Matches scope against assets" --> A1
    A12 -- "Uses configured LLM provider" --> A5
    A12 -- "Captures chat turns" --> A6
    A12 -- "Guards chat tool calls" --> A7
    A13 -- "Snapshots and removes graph..." --> A1
    A13 -- "Drains runtime before deletion" --> A2
    A13 -- "Archives activity and traces" --> A6
    A13 -- "Exports traffic and evidence" --> A8
    A13 -- "Restores finding workflow data" --> A9
    A13 -- "Preserves scope and source ..." --> A11
    A14 -- "Resolves notification asset..." --> A1
    A15 -- "Configures custom assistant..." --> A3
    A15 -- "Binds tools MCP and skills" --> A4
    A15 -- "Binds LLM profile" --> A5
    A15 -- "Watches captured tool-call ..." --> A6
    A15 -- "Watches finding and retest ..." --> A9
    A15 -- "Runs triggered conversations" --> A12
```

## Chapters

1. [Dual-Graph Knowledge Model](01_dual_graph_knowledge_model.md)
2. [Task Orchestration Engine](02_task_orchestration_engine.md)
3. [Task Scope, Coverage, and Source Inheritance](03_task_scope_coverage_and_source_inheritance.md)
4. [Agent Roles and ToolSet](04_agent_roles_and_toolset.md)
5. [LLM Provider, Routing, and Failover](05_llm_provider_routing_and_failover.md)
6. [Tool Assembly, Catalog, and Deferred Gating](06_tool_assembly_catalog_and_deferred_gating.md)
7. [Safety Interception and Review](07_safety_interception_and_review.md)
8. [Session Capture, Trace, and Cancellation](08_session_capture_trace_and_cancellation.md)
9. [Traffic Recording and Evidence Binding](09_traffic_recording_and_evidence_binding.md)
10. [Finding Workflow, Reporting, and Retesting](10_finding_workflow_reporting_and_retesting.md)
11. [Notification Delivery and Filtering](11_notification_delivery_and_filtering.md)
12. [Chat Conversations and Side Questions](12_chat_conversations_and_side_questions.md)
13. [Cold-Node Compaction and Digests](13_cold_node_compaction_and_digests.md)
14. [Task Archiving, Restoration, and Deletion](14_task_archiving_restoration_and_deletion.md)
15. [Custom Agents, Prompts, and Triggers](15_custom_agents_prompts_and_triggers.md)


