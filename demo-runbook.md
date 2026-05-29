# Demo Runbook – Cluster Right-Sizing Super Metrics

## Objective

Create a cluster-level view showing CPU workload, memory workload, total VM count, oversized VM count, and undersized VM count.

## Demo Story

“Operations leadership wants to know which clusters have the highest rightsizing opportunity. The data exists at VM level, but we need to expose it at cluster level.”

## Super Metrics

### Total Oversized VMs

```text
SUM(${adaptertype=VMWARE, objecttype=VirtualMachine, metric=summary|isOversized, depth=2})
```

### Total Undersized VMs

```text
SUM(${adaptertype=VMWARE, objecttype=VirtualMachine, metric=summary|undersized, depth=2})
```

## Steps

1. Open Aria Operations.
2. Navigate to **Configure / Configurations / Super Metrics**.
3. Click **Add**.
4. Name: `Total Oversized VMs`.
5. Object Type: `vCenter > Cluster Compute Resource`.
6. Enter formula.
7. Validate.
8. Preview against a known cluster.
9. Enable in Default or relevant policy.
10. Create.
11. Repeat for `Total Undersized VMs`.
12. Create a **List View** with subject `Cluster Compute Resource`.
13. Add CPU Workload, Memory Workload, Total Number of VMs.
14. Add the two Super Metrics.
15. Save and show preview.

## Closing Talk Track

“This approach shows how Aria Operations can convert VM-level telemetry into cluster-level operational intelligence. It also demonstrates object relationship understanding, depth control, policy activation, and dashboard/reporting value.”
