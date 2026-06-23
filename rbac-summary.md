# Azure RBAC Implementation Summary

## Overview
This document explains the Role-Based Access Control (RBAC) implementation used in this project to simulate a multi-team cloud environment.

---

## Subscription-Level Access

The user account has the following role:

- Role: Owner
- Scope: Subscription level
- Type: Inherited

This provides full administrative access to all resources within the subscription.

---

## Resource Group-Level RBAC Attempt

A role assignment was configured at the resource group level:

- Resource Group: rg-webapp-prod-eastus
- Role: Reader
- Scope: Resource Group level

However, no additional users or groups were available in the subscription to assign permissions to. As a result, only inherited Owner access was active.

---

## RBAC Concepts Demonstrated

### Owner Role
- Full control over all resources
- Can manage access and assign roles
- Inherited at subscription level

### Reader Role
- Read-only access to resources
- Used to demonstrate least privilege principle

---

## Multi-Team Simulation Approach

Although multiple users were not available, team separation was simulated using:

- Resource Groups (Dev vs Prod separation)
- Tagging strategy (dev-team vs prod-team)
- Naming conventions aligned to environments

---

## Conclusion

RBAC in Azure provides hierarchical access control at:
- Subscription level
- Resource Group level
- Individual resource level

This project demonstrates how enterprise-level access control is structured, even in a single-user environment.