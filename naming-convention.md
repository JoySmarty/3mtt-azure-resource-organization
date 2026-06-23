# Azure Naming Convention Strategy

## Overview
This document defines the naming convention used to organize Azure resources in this project. The goal is to ensure consistency, clarity, and scalability across environments (development and production).

---

## Naming Pattern

All resources follow this structure:


<resource-type>-<project>-<environment>-<region>-<instance>


---

## Resource Naming Standards

### Resource Groups
- rg-webapp-dev-eastus
- rg-webapp-prod-eastus

---

### Virtual Network
- vnet-webapp-dev-eastus
- vnet-webapp-prod-eastus

---

### Network Security Group
- nsg-webapp-dev
- nsg-webapp-prod

---

### Storage Account
- stwebappdeveastus01
- stwebappprodeastus01

---

### Virtual Machine
- vm-webapp-dev-eastus-01
- vm-webapp-prod-eastus-01

---

## Naming Rules

- All lowercase
- Hyphen-separated format
- No personal names used
- Environment is always included (dev/prod)
- Region included for clarity (where applicable)
- Numeric suffix used for scalability (01, 02, etc.)

---

## Purpose

This naming strategy ensures:
- Easy identification of resources
- Clear separation between environments
- Scalable architecture design
- Improved governance and maintainability

