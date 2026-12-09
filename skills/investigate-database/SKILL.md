---
name: investigate-database
description: Investigate a data infrastructure performance question with DBGorilla evidence. Use when the user asks why a query or database is slow, what is blocking, what changed in a schema, or whether an index or setting would help.
---

# Investigate a database with DBGorilla

Answer from DBGorilla tool results, never from assumption. Every identifier you
pass to a tool must have come out of an earlier tool result.

## 1. Ground the target first

1. `discover_components`: pick the component the user means. If more than one
   fits, ask which.
2. `get_topology_overview` with that `component_id`: note the `member_id`
   values (servers), the scope names (databases) and the recent snapshots.

Never guess a `member_id`, a scope, a snapshot id or a fingerprint.

## 2. Discover before you query a family

| before using | call first |
|---|---|
| `get_metric_timeseries`, `get_metric_ratio_timeseries`, `get_correlated_metrics` | `discover_metrics` |
| `get_top_workload`, `get_workload_overview`, `compare_workload`, `search_workloads` | `discover_workloads` |
| `get_activity_breakdown`, `get_activity_connections`, `get_activity_samples`, `get_blocking_sessions`, `get_session_timeline` | `discover_activity` |

Pass explicit `start` and `end` times in ISO 8601 UTC.

## 3. Pick the route

- **A query got slower.** `compare_workload` across the two periods, then
  `investigate_workload` with a fingerprint from that result.
- **Find a query by its text.** `search_workloads`, then `investigate_workload`.
- **Locks or a pile-up.** `get_blocking_sessions`, then `get_session_timeline`
  or `get_activity_samples`.
- **Schema change.** `list_topology_snapshots`, `compare_topology_snapshots`,
  then `inspect_topology_object` or `get_topology_object_history`.
- **Has this been looked at before.** `search_investigations`, then
  `get_investigation_report`; `list_recommendations`, then
  `view_recommendation`.
- **How does DBGorilla itself work.** `list_dbgorilla_product_documentation`,
  then `read_dbgorilla_product_documentation`.

## 4. Plans and what-ifs: two different tools

- `run_explain` reads the current plan from the **live** database. It is
  plan-only and never executes the statement. Say that it touched production.
- `run_experiment` tests a change (an index, a setting) on a **throwaway
  clone**. Use `planner_replay` with `stats_tables` for plan and cost what-ifs,
  `synthetic_execution` with `population` for real timings on generated rows.
  Report what the script printed, and say the result came from a clone.

Never test a hypothetical change with `run_explain`, and never present a clone
timing as a production timing.

## 5. Read the numbers correctly

- `get_activity_breakdown` returns active load (average active sessions), not
  a number of connections. Use `get_activity_connections` for counts.
- Ratio metrics are fractions. Multiply by 100 to show a percentage.
- `view_dashboard` returns chart definitions, not the data. Fetch the series
  with the metric tools.
- `investigate_workload` returns query text, which can be sensitive. Quote only
  what the answer needs.

## 6. Answer

Lead with the finding. Name the time window and the snapshot age. Separate what
the tools measured from what you infer, and say what evidence is missing.
