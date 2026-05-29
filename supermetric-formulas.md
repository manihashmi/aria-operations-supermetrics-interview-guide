# Super Metric Formula Library

> Validate all metric keys in your own VMware Aria Operations environment before production use.

| # | Name | Formula | Use Case |
|---|---|---|---|
| 1 | Max CPU Ready % | `max(${adaptertype=VMWARE, objecttype=VirtualMachine, metric=cpu\|readyPct, depth=3})` | Find worst CPU Ready VM |
| 2 | Max Memory Balloon % | `max(${adaptertype=VMWARE, objecttype=VirtualMachine, metric=mem\|balloonPct, depth=3})` | Detect memory pressure |
| 3 | Sum Provisioned vCPUs | `sum(${adaptertype=VMWARE, objecttype=VirtualMachine, metric=cpu\|corecount_provisioned, depth=3})` | App/group capacity |
| 4 | Sum Provisioned Memory GB | `sum(${adaptertype=VMWARE, objecttype=VirtualMachine, metric=mem\|guest_provisioned, depth=3})/1048576` | Memory capacity |
| 5 | Average CPU Usage | `avg(${adaptertype=VMWARE, objecttype=VirtualMachine, metric=cpu\|usage_average, depth=3})` | Group-level CPU average |
| 6 | Count CPU > 60% | `count(${adaptertype=VMWARE, objecttype=VirtualMachine, metric=cpu\|usage_average, depth=8, where=($value > 60)})` | Hot workload count |
| 7 | Count CPU > 70% OR Mem > 60% | `count(${adaptertype=VMWARE, objecttype=VirtualMachine, metric=cpu\|usage_average, depth=8, where=($value > 70 \|\| ${metric=mem\|usage_average} > 60)})` | Heavily utilized VMs |
| 8 | Running VMs excluding vCLS | `sum({THIS: Summary\|Number of Running VMs}) - count({Virtual Machine: Configuration\|Name, depth=8, where = ($value contains 'vCLS')})` | Cleaner cluster VM count |
| 9 | Count Backup Tag VMs | `count({Virtual Machine: Summary\|vSphere Tag, depth=8, where = ($value contains 'Backup-daily')})` | Governance/backup compliance |
| 10 | Snapshot Exists Flag | `{THIS: Disk Space\|Snapshot Space} > 0 ? 1 : 0` | Snapshot alert/compliance |
| 11 | Cluster Specific Threshold | `count({This Resource: config\|name, where = ($value equals 'Cluster-01a')}) == 1 ? 2 : 4` | Cluster-specific policy |
| 12 | vCPU Count Equals 4 | `count(${this, metric=cpu\|corecount_provisioned, depth=1, where=($value == 4)}) ? 1 : 0` | vCPU drift alert |
| 13 | Total Undersized VMs | `SUM(${adaptertype=VMWARE, objecttype=VirtualMachine, metric=summary\|undersized, depth=2})` | Cluster right-sizing |
| 14 | Total Oversized VMs | `SUM(${adaptertype=VMWARE, objecttype=VirtualMachine, metric=summary\|isOversized, depth=2})` | Cluster right-sizing |
