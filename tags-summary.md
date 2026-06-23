# Azure Tagging Strategy

## Overview
Tags are used to classify Azure resources for cost tracking, governance, and organizational clarity. A consistent tagging strategy was applied across both development and production environments.

---

## Standard Tags Used

The following key-value pairs were applied:

| Key         | Development Value | Production Value |
|-------------|------------------|------------------|
| environment | development      | production       |
| owner       | dev-team         | prod-team        |
| project     | webapp           | webapp           |
| costCenter  | teamA            | teamB            |

---

## Resources Tagged

Tags were applied consistently across:
- Virtual Machines
- Virtual Networks
- Network Security Groups
- Storage Accounts
- Resource Groups

---

## Tagging Best Practices Followed

- Consistent naming across all resources
- Environment-based tagging for separation
- Cost allocation via costCenter tag
- Ownership defined using team-based values (not personal names)

---

## Importance of Tags

Tags enable:
- Cost tracking and chargeback
- Resource organization at scale
- Automation and reporting
- Governance enforcement