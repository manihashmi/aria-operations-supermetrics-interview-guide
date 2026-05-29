# VMware Aria Operations Super Metrics – Interview & Demo Guide

**Purpose:** GitHub-ready interview guide for explaining and demonstrating VMware Aria Operations / vRealize Operations Super Metrics.

This guide is optimized for:
- Technical Account Manager / Senior TAM interviews
- VMware Aria Operations / vROps deep-dive discussions
- Customer-facing whiteboard explanation
- Live demo preparation
- GitHub portfolio documentation

> **Version note:** Metric keys may vary slightly between vRealize Operations, VMware Aria Operations 8.x, and VCF Operations versions. Always validate formulas in the Super Metric editor and preview against a real object before using them in production.

---

## 1. Executive Explanation

A **Super Metric** is a custom metric in VMware Aria Operations built from a mathematical expression that combines one or more existing metrics or properties across one or more object types.

In practical terms, Super Metrics are used when:
- The required metric does not exist out of the box.
- You need to aggregate VM-level values at cluster, datacenter, custom group, or application level.
- You need conditional logic for dashboards, alerts, views, reports, and symptoms.
- You need to convert technical telemetry into operational, SLA, capacity, or executive-level indicators.

Interview-ready statement:

> “I use Super Metrics when native Aria Operations metrics do not directly answer the operational question. For example, if a cluster view does not expose total oversized or undersized VMs, I create a cluster-level Super Metric that sums VM-level right-sizing indicators using the correct relationship depth, validate it with preview, enable it in policy, and then expose it in dashboards, views, reports, or alert symptoms.”

---

## 2. Core Concepts

### 2.1 Object Type

A Super Metric is assigned to an object type such as Virtual Machine, Host System, Cluster Compute Resource, Datacenter, vSphere World, Custom Group, or application/business service object. The assignment defines where the result is calculated and where it appears.

### 2.2 `THIS`

`THIS` refers to the object where the Super Metric is being calculated.

```text
{THIS: Disk Space|Snapshot Space} > 0 ? 1 : 0
```

This means: look at the current object, read its Snapshot Space metric, and return `1` if snapshot space is greater than zero; otherwise return `0`.

### 2.3 `depth`

`depth` controls how far Aria Operations traverses the object relationship tree.

Example relationship:

```text
Datacenter -> Cluster Compute Resource -> Host System -> Virtual Machine
```

If the Super Metric is assigned to **Cluster Compute Resource**:
- Cluster itself = `depth=0`
- Host System below cluster = `depth=1`
- Virtual Machine below cluster = `depth=2`
- Datacenter above cluster may require negative depth depending on relationship traversal

Interview statement:

> “Depth is one of the most common reasons Super Metrics fail. If I assign a metric to Cluster Compute Resource but need VM metrics, I must traverse down to the VM objects using the correct depth, often `depth=2` for cluster-to-VM scenarios.”

### 2.4 Policy Enablement

Creating and validating a Super Metric is not enough. It must be enabled in the relevant policy. After enabling it, allow collection cycles before expecting it to appear under Super Metrics, dashboards, views, or symptoms.

### 2.5 Preview and Validation

Before production use:
1. Validate syntax.
2. Preview against a known object.
3. Check expected object count.
4. Confirm units and scale.
5. Enable in the correct policy.
6. Confirm data appears after collection cycles.

---

## 3. Interview Whiteboard Flow

```text
Business Question
      ↓
Is native metric available?
      ↓
No → Identify object type and source metric
      ↓
Understand relationship depth
      ↓
Build formula using sum/max/avg/count/where/if-else
      ↓
Preview and validate
      ↓
Enable in policy
      ↓
Use in dashboard, view, report, alert, or symptom
```

Example explanation:

> “For a cluster right-sizing dashboard, the business question is: how many VMs are oversized or undersized per cluster? The cluster object does not directly expose these VM-level indicators. So I create Super Metrics at Cluster Compute Resource level, aggregate VM-level `isOversized` or `undersized` metrics using `SUM`, set depth to reach descendant VMs, validate the formula, enable it in policy, and add it to a list view.”

---

## 4. Formula Library

### 4.1 Maximum CPU Ready % across VMs

```text
max(${adaptertype=VMWARE, objecttype=VirtualMachine, metric=cpu|readyPct, depth=3})
```

Use case: identify the worst CPU Ready workload inside a cluster, custom group, or application group.

### 4.2 Maximum Memory Balloon % across VMs

```text
max(${adaptertype=VMWARE, objecttype=VirtualMachine, metric=mem|balloonPct, depth=3})
```

Use case: detect the VM with the highest memory ballooning pressure.

### 4.3 Sum of vCPUs Provisioned

```text
sum(${adaptertype=VMWARE, objecttype=VirtualMachine, metric=cpu|corecount_provisioned, depth=3})
```

Use case: show total provisioned vCPUs for all VMs in a custom group or container object.

### 4.4 Sum of Provisioned Memory in GB

```text
sum(${adaptertype=VMWARE, objecttype=VirtualMachine, metric=mem|guest_provisioned, depth=3})/1048576
```

Use case: show total provisioned VM memory in GB. Validate the unit in your environment.

### 4.5 Average CPU Usage across VMs

```text
avg(${adaptertype=VMWARE, objecttype=VirtualMachine, metric=cpu|usage_average, depth=3})
```

Use case: show average CPU usage across all VMs in a group. Pair with max/outlier metrics.

### 4.6 Count VMs with CPU Usage above 60%

```text
count(${adaptertype=VMWARE, objecttype=VirtualMachine, metric=cpu|usage_average, depth=8, where=($value > 60)})
```

Use case: capacity planning and workload hot-spot detection.

### 4.7 Count Heavily Utilized VMs: CPU > 70% OR Memory > 60%

```text
count(${adaptertype=VMWARE, objecttype=VirtualMachine, metric=cpu|usage_average, depth=8, where=($value > 70 || ${metric=mem|usage_average} > 60)})
```

Use case: identify VMs with high CPU or high memory utilization.

### 4.8 Count Running VMs excluding vCLS VMs

```text
sum({THIS: Summary|Number of Running VMs}) - count({Virtual Machine: Configuration|Name, depth=8, where = ($value contains 'vCLS')})
```

Use case: report real workload VM count by excluding vSphere Cluster Services VMs.

### 4.9 Count VMs with a Specific vSphere Tag

```text
count({Virtual Machine: Summary|vSphere Tag, depth=8, where = ($value contains 'Backup-daily')})
```

Use case: count VMs assigned to a backup, environment, owner, or application tag.

### 4.10 Count VMs with Tag A AND Tag B

```text
count({Virtual Machine: Summary|vSphere Tag, depth=8, where = ($value contains 'Backup-daily' && $value contains 'Backup-Windows')})
```

### 4.11 Count VMs with Tag A OR Tag B

```text
count({Virtual Machine: Summary|vSphere Tag, depth=8, where = ($value contains 'Backup-daily' || $value contains 'Backup-Windows')})
```

### 4.12 Snapshot Space Exists Flag

```text
{THIS: Disk Space|Snapshot Space} > 0 ? 1 : 0
```

Use case: binary snapshot alert/compliance flag.

### 4.13 Cluster-Specific pCPU:vCPU Threshold

```text
count({This Resource: config|name, where = ($value equals 'Cluster-01a')}) == 1 ? 2 : 4
```

Use case: assign a stricter overcommit threshold to one cluster.

### 4.14 vCPU Count Change Detection

```text
count(${this, metric=cpu|corecount_provisioned, depth=1, where=($value == 4)}) ? 1 : 0
```

Use case: alert if a VM no longer has exactly 4 vCPUs.

### 4.15 Total Undersized VMs at Cluster Level

```text
SUM(${adaptertype=VMWARE, objecttype=VirtualMachine, metric=summary|undersized, depth=2})
```

Use case: cluster right-sizing list view.

### 4.16 Total Oversized VMs at Cluster Level

```text
SUM(${adaptertype=VMWARE, objecttype=VirtualMachine, metric=summary|isOversized, depth=2})
```

Alternative metric key to validate:

```text
SUM(${adaptertype=VMWARE, objecttype=VirtualMachine, metric=summary|oversized, depth=2})
```

### 4.17 VM Availability Style Formula

```text
${this, metric=sys|poweredOn} * ceil(min([max([${this, metric=sys|osUptime_latest}, ${this, metric=mem|nonzero_active}, ${this, metric=virtualDisk:Aggregate of all instances|commandsAveraged_average, depth=1}, ${this, metric=net|usage_average}]), 1])) * min([300, ${this, metric=sys|osUptime_latest}]) / 3
```

### 4.18 Host Availability Style Formula

```text
${this,metric=sys|poweredOn} * ceil(min([max([${this, metric=sys|uptime_latest}, ${this, metric=mem|workload}, ${this, metric=disk:Aggregate of all instances|commandsAveraged_average}, ${this, metric=net|usage_average}]), 1])) * min([300, ${this, metric=sys|uptime_latest}]) / 3
```

---

## 5. Right-Sizing Demo Scenario

### Business Scenario

The operations manager wants a cluster-level list view showing cluster name, CPU workload, memory workload, total VM count, total oversized VMs, and total undersized VMs.

### Problem

The cluster object does not directly expose total oversized and undersized VM counts.

### Solution

Create two Super Metrics at **Cluster Compute Resource** level:

```text
SUM(${adaptertype=VMWARE, objecttype=VirtualMachine, metric=summary|isOversized, depth=2})
```

```text
SUM(${adaptertype=VMWARE, objecttype=VirtualMachine, metric=summary|undersized, depth=2})
```

### Steps

1. Go to **Operations / Configure / Configurations / Super Metrics**.
2. Click **Add**.
3. Name the first metric: `Total Oversized VMs`.
4. Assign object type: `vCenter > Cluster Compute Resource`.
5. Build formula using `SUM`, object type `Virtual Machine`, metric `Summary|isOversized`, and `depth=2`.
6. Validate and preview.
7. Select the policy where it should be enabled.
8. Create the Super Metric.
9. Repeat for `Total Undersized VMs`.
10. Create a List View using subject `Cluster Compute Resource`.
11. Add native metrics: CPU Workload, Memory Workload, Total Number of VMs.
12. Add Super Metrics: Total Oversized VMs and Total Undersized VMs.
13. Save the view.

### Interview Explanation

> “This demo proves I understand the Aria Operations object model. Instead of trying to force a VM metric into a cluster view, I use a Super Metric assigned to the cluster object and traverse down to descendant VMs using depth. Then I expose the result in a list view for operational reporting.”

---

## 6. Customer-Facing Use Cases

### Capacity Management

- Count VMs with CPU usage > 60%.
- Sum provisioned vCPUs by application.
- Sum provisioned memory by business group.
- Count oversized and undersized VMs by cluster.

Business value: better capacity forecasting, reduced overprovisioning, and more accurate rightsizing reports.

### Performance Management

- Max CPU Ready across application VMs.
- Max memory ballooning across cluster.
- Count high CPU or high memory VMs.

Business value: identify contention quickly, prioritize hot workloads, and support SLA reporting.

### Governance and Compliance

- Count VMs with required backup tag.
- Count VMs missing production tags.
- Flag VMs with snapshots.

Business value: improve backup compliance, detect unmanaged workloads, and support audit readiness.

### SLA and Availability

- VM availability style calculation.
- Host availability style calculation.
- Planned maintenance adjustment logic.

Business value: create customized SLA dashboards aligned to business reporting.

---

## 7. Interview Q&A

### Q1. What is a Super Metric?

A Super Metric is a custom metric derived from a formula using existing metrics or properties. It can combine data from one or more object types and can be used in dashboards, reports, views, symptoms, and alerts.

### Q2. When would you create a Super Metric?

When the metric required by the business or operations team is not available out of the box. For example, if I need total oversized VMs per cluster but the cluster object does not directly expose that number, I create a Super Metric to aggregate VM-level indicators.

### Q3. What is the difference between `THIS` and object type selection?

`THIS` refers to the current object where the Super Metric is calculated. Object type selection lets the formula traverse to related objects, such as collecting VM metrics from a cluster-level Super Metric.

### Q4. What is `depth`?

`depth` tells Aria Operations how far to traverse the object relationship tree. If the metric is assigned to a cluster but needs VM-level data, depth must reach the VM objects.

### Q5. Why does a Super Metric validate but not appear in views?

Most commonly, it was not enabled in the relevant policy, or not enough collection cycles have passed. It may also be assigned to the wrong object type.

### Q6. How do you troubleshoot a Super Metric?

Confirm object type, metric key, relationship depth, formula syntax, preview result, policy enablement, collection cycle, and dashboard/view subject.

### Q7. What is `$value` in a `where` clause?

`$value` is the current value of the metric being evaluated in the filter. For example, in a CPU usage formula, `$value > 60` means only include objects where CPU usage is greater than 60%.

### Q8. How do you use tags in Super Metrics?

You can query the VM tag metric and filter with `contains`, `&&`, or `||`. This helps create governance metrics such as VMs with backup tags, production tags, owner tags, or compliance tags.

### Q9. What are the risks of Super Metrics?

Wrong depth, wrong object type, wrong metric key, policy not enabled, heavy formulas over large environments, and dashboards that average away important outliers.

### Q10. How would you explain Super Metrics to a CIO?

Super Metrics convert raw infrastructure telemetry into business-specific KPIs, such as non-compliant VM count, application groups under pressure, rightsizing opportunity, or SLA indicators.

---

## 8. Live Demo Script

### Demo Title

**Building a Cluster Right-Sizing View using Super Metrics**

### Opening

“Today I’ll show how Aria Operations Super Metrics can convert VM-level right-sizing telemetry into cluster-level operational insight.”

### Step 1: Explain the Problem

“Out of the box, the cluster object may not show total oversized and undersized VM counts exactly the way the operations team wants in a list view.”

### Step 2: Explain the Object Model

“Cluster Compute Resource has descendant Host Systems and Virtual Machines. Since the metric exists at VM level, I need to assign the Super Metric to the cluster and use the correct depth to reach VMs.”

### Step 3: Create Total Oversized VMs

```text
SUM(${adaptertype=VMWARE, objecttype=VirtualMachine, metric=summary|isOversized, depth=2})
```

### Step 4: Create Total Undersized VMs

```text
SUM(${adaptertype=VMWARE, objecttype=VirtualMachine, metric=summary|undersized, depth=2})
```

### Step 5: Enable Policy

“After validation, I select the policy because without policy activation the Super Metric will not be collected.”

### Step 6: Create List View

Add CPU Workload, Memory Workload, Total VM Count, Total Oversized VMs, and Total Undersized VMs.

### Step 7: Close with Business Value

“This gives operations and leadership a clear view of which clusters have rightsizing opportunities and where capacity can be optimized.”

---

## 9. Troubleshooting Cheatsheet

| Symptom | Likely Cause | Fix |
|---|---|---|
| Formula validates but no data appears | Policy not enabled | Enable Super Metric in assigned policy |
| Preview shows no data | Wrong object selected | Preview against correct object type |
| Metric returns zero | Wrong depth | Validate relationship tree |
| Metric not available in view | View subject mismatch | Use same object type as Super Metric assignment |
| Syntax error using `where` | Duplicate objecttype/adaptertype inside nested condition | Switch to unformatted mode and simplify nested metric reference |
| Tag filter fails | Case sensitivity or tag format mismatch | Confirm tag string exactly as shown in Aria Operations |
| Count looks inflated | vCLS/system VMs included | Add name or tag exclusion logic |
| Formula works in one version but not another | Metric key changed | Select metric from editor instead of typing manually |

---

## 10. Best Practices

1. Start with the business question, not the formula.
2. Identify the object where the answer should appear.
3. Validate the source metric exists.
4. Draw the object relationship path.
5. Use the minimum required relationship depth.
6. Prefer simple formulas for production dashboards.
7. Use preview before saving.
8. Enable in the right policy.
9. Use clear names and descriptions.
10. Export Super Metrics for backup and reuse.
11. Avoid overly complex formulas in very large environments unless tested.
12. Document metric assumptions and version-specific keys.

---

## 11. GitHub Repository Structure

```text
aria-operations-supermetrics-interview-guide/
├── README.md
├── formulas/
│   ├── supermetric-formulas.md
│   └── supermetric-formulas.json
├── runbooks/
│   ├── demo-runbook.md
│   └── troubleshooting.md
└── git-push-commands.txt
```

---

## 12. Git Commands

```bash
git init
git add .
git commit -m "Add VMware Aria Operations Super Metrics interview guide"
git branch -M main
git remote add origin https://github.com/<your-username>/aria-operations-supermetrics-interview-guide.git
git push -u origin main
```

---

## 13. Source References

- VMware Cloud Foundation Blog – My Top 15 vRealize Operations Super Metrics  
  https://blogs.vmware.com/cloud-foundation/2020/09/15/my-top-15-vrealize-operations-super-metrics/

- vNote42 – VMware Aria Operations: go beyond standard Super Metrics  
  https://vnote42.net/2023/04/26/vmware-aria-operations-go-beyond-standard-super-metrics/

- The Cloud Xpert – Creating Super Metrics for Counting Ascendent/Descendent Object Metrics in a List View  
  https://thecloudxpert.net/2025/04/11/creating-supermetrics-to-show-vm-rightsizing/

- Broadcom TechDocs – Super Metric Functions and Operators  
  https://techdocs.broadcom.com/us/en/vmware-cis/aria/aria-operations/8-16/vmware-aria-operations-configuration-guide-8-16/configuring-super-metrics/super-metrics-tab/super-metric-functions-and-operators.html

- Broadcom TechDocs – Configuring Super Metrics  
  https://techdocs.broadcom.com/us/en/vmware-cis/aria/aria-operations/8-16/vmware-aria-operations-configuration-guide-8-16/configuring-super-metrics.html
