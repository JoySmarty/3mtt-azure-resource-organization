# 3mtt-azure-resource-organization
azure resource organization

# Azure Resource Organization and Governance Project

## 📌 Project Overview

This project demonstrates the principles of cloud governance, resource organization, and access control in Microsoft Azure. It focuses on how Subscriptions, Resource Groups, naming conventions, tagging strategies, and RBAC can be used to build scalable and manageable cloud environments.

The goal is to simulate a real-world multi-environment architecture (Development and Production) using Azure best practices.

---

## 🏗️ Architecture Design

Two environments were created to simulate real-world deployment separation:

### 🧪 Development Environment
- Resource Group: rg-webapp-dev-eastus
- Region: East US
- Resources:
  - Virtual Network (vnet-webapp-dev-eastus)
  - Network Security Group (nsg-webapp-dev)
  - Storage Account (stwebappdeveastus01)
  - Virtual Machine (vm-webapp-dev-eastus-01)

---

## 🧭 Azure Resource Hierarchy Diagram

The architecture follows Azure’s hierarchical structure:

Subscription
│
├── Resource Group (Dev)
│ ├── Virtual Network
│ ├── Subnet
│ ├── Network Security Group
│ ├── Storage Account
│ └── Virtual Machine
│
└── Resource Group (Prod)
├── Virtual Network
├── Subnet
├── Network Security Group
├── Storage Account
└── Virtual Machine

### Explanation

This hierarchy ensures:
- Clear separation between Dev and Prod environments
- Centralized billing under a single subscription
- Independent lifecycle management per resource group
- Easier governance and cost tracking

## 🧭 Azure Hierarchy Diagram

Tenant
│
└── Management Group (optional in this project)
    │
    └── Subscription
        │
        ├── Resource Group (Dev)
        ├── Resource Group (Prod)
        ├── Resource Group (Staging)
        └── Resource Group (Shared Services)

## 📜 Azure Policy for Governance Enforcement

Azure Policy is used to enforce rules and ensure consistency across resources in a subscription.

---

## 🎯 Purpose of Azure Policy in this project

Azure Policy helps to:
- Enforce naming conventions
- Ensure required tags exist
- Prevent non-compliant resource creation
- Maintain governance at scale

---

## 🧪 Example Policies That Can Be Applied

### 1. Require Tags Policy
Ensures all resources must have:
- environment
- owner
- project
- costCenter

---

### 2. Enforce Naming Convention Policy
Ensures resource names follow pattern:


<resource>-webapp-<env>-<region>-<number>


---

### 3. Allowed Locations Policy
Restricts deployment to approved regions such as:
- East US
- West Europe

---

## 🧠 Why Azure Policy Matters

Without policies:
- Resources can be inconsistent
- Cost tracking becomes difficult
- Governance breaks in multi-team environments

With policies:
- Cloud environment becomes standardized
- Compliance is enforced automatically
- Scaling becomes safer and predictable

### 🚀 Production Environment
- Resource Group: rg-webapp-prod-eastus
- Region: East US
- Resources:
  - Virtual Network (vnet-webapp-prod-eastus)
  - Network Security Group (nsg-webapp-prod)
  - Storage Account (stwebappprodeastus01)
  - Virtual Machine (vm-webapp-prod-eastus-01)

---

## 💻 Compute Resources

- Development VM: vm-webapp-dev-eastus-01
- Production VM: vm-webapp-prod-eastus-01

Both VMs were created using standard Azure configurations for testing resource deployment and governance structure.

---

## 💾 Storage Resources

- Development Storage: stwebappdeveastus01
- Production Storage: stwebappprodeastus01

Storage accounts were used to demonstrate resource grouping and environment isolation.

---

## 🌐 Networking

Each environment includes:
- Virtual Network (VNet)
- Subnet configuration
- Network Security Group (NSG)

### NSG Rules Implemented
- Allow SSH (port 22) for Linux VM access
- Allow HTTP (80)
- Allow HTTPS (443)

---

## 🏷️ Tagging Strategy

A consistent tagging strategy was applied across all resources:

| Key         | Dev Value   | Prod Value   |
|-------------|------------|-------------|
| environment | development | production  |
| owner       | dev-team   | prod-team   |
| project     | webapp     | webapp      |
| costCenter  | teamA      | teamB       |

Tags were applied to:
- Resource Groups
- Virtual Machines
- Storage Accounts
- Networking resources

---

## 🔐 RBAC Implementation

### Subscription Level Access
- Role: Owner
- Scope: Subscription (inherited)

### Resource Group Level
- Attempted Role: Reader
- Scope: rg-webapp-prod-eastus
- No additional users were available for assignment
- Access remained inherited from subscription Owner role

---

## 📸 Evidence

The `/screenshots` folder contains proof of:
- Resource group creation
- Virtual network configuration
- NSG rules
- Storage accounts
- Virtual machines
- Tagging configuration
- RBAC settings

---

## 💰 Cost Awareness

All resources were deleted after validation to avoid unnecessary costs.

---

## 🧠 Key Learnings

- Azure resource organization improves scalability and governance
- Naming conventions are critical for clarity in cloud environments
- Tags enable cost tracking and accountability
- RBAC enforces security and access control boundaries
- Resource groups are fundamental units of lifecycle management

---

## 🚀 Conclusion

This project demonstrates how to design a structured and governed Azure environment using best practices in naming, tagging, networking, and access control.

It simulates a real-world DevOps/cloud engineering setup with proper separation of environments and resource lifecycle management.