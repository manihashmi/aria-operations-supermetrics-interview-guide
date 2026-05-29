# Super Metrics Troubleshooting Guide

## Common Issues

### 1. Super Metric validates but no data appears

Likely cause: policy not enabled or collection cycle not completed.

Fix: enable the Super Metric in the relevant policy and wait one or two collection cycles.

### 2. Preview shows empty result

Likely cause: wrong preview object, object type, or relationship depth.

Fix: preview against an object that has the expected descendants. Validate object relationships using the Object Relationship widget.

### 3. Count is incorrect

Likely cause: system VMs such as vCLS are included, depth includes more objects than expected, or tag filter is too broad.

Fix: add filtering with `where`, use name/tag exclusion, and validate inventory relationship.

### 4. Tag query fails

Likely cause: case sensitivity, tag string mismatch, or tag category/value formatting.

Fix: copy exact tag string from metric view and test with a simple `contains` first.

### 5. Formula breaks after upgrade

Likely cause: metric key changed, object type changed, or management pack changed.

Fix: re-select metric from the editor and document version-specific keys.
