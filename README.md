# Alert Triage Workflow

## Demo & Prototype

- 🎥 **Video walkthrough:** [Cloud Alert Triage Workflow (Google Drive)](https://drive.google.com/file/d/19E2uGdqXOiG-aRw476xdbGcQ1u5Deg6B/view?usp=share_link)
- 🎨 **Figma prototype:** [Cloud Alert Triage](https://www.figma.com/design/NblaiiN945s3gblIiudctx/Cloud-Alert-Triage?node-id=0-1&t=Tb8ms3yZC5mhEnoj-1)

## What is Alert Triage?

Alert Triage is the process of reviewing, validating, and prioritising incoming alerts in the cyber security domain, prioritising the threats and what do to next.

## Problem statement

When a high severity cloud alert arises, the on-call security engineer needs to confirm what triggered it, identify which team can fix it and verify the fix worked. Engineers have to switch between tools to understand an alert, find the team responsible, and check whether the fix worked. This slows down triage and makes it easier to close an alert before confirming that the issue is fixed.

## User persona

The primary user is the on-call cloud security engineer who triages alerts across several cloud platforms. They review the evidence of the issue, assign remediation, and decide when to close the alert. The Cloud platform team owns the changes to production infrastructure.

## Proposed workflow

1. **Alert queue:** The engineer prioritizes an alert based on severity, account, status, and detection time.
2. **Investigation & remediate:** The engineer sees that `sg-prod-web` allows inbound SSH from any IPv4 address and is attached to an instance using public IP. Then he/she assigns remediation to the Cloud Platform team.
3. **Verify & resolve:** The Cloud Platform team reports removing the rule. A fresh check confirms the rule is removed from the security group and the on-call security engineer closes the alert. If the verification is pending or fails, the alert remains open.

## MVP

1. Alert Queue
2. Resource level evidence
3. Team assignment
4. Verification of fix before closure.

## Success metrics

1. **Time to triage:** Median time from detection to assigning remediation
2. **Time to verify fix:** Median time from assignment to finding a fix for the resource.
3. **Verified closure rate:** Percentage of alerts closed as remediated that had passed post fix checks, before closure.

## Repository contents

| File                                            | Description                                                         |
| ----------------------------------------------- | ------------------------------------------------------------------- |
| `Alert Triage Workflow.pdf`                   | Write-up of the problem, persona, workflow, MVP and success metrics |
| `Cloud Alert Triage Workflow.mov`             | Video walkthrough of the prototype                                  |
| `Product Mgmt Trainee Problem Statement.docx` | Original assignment problem statement                               |
