---
title: Resource Pools & Scoped Project Access
sidebar_label: Resource Pools
---

# Resource Pools & Scoped Project Access

GNS3 3.1 introduces native **Resource Pools**, an enterprise multi-tenancy and resource-governance architecture designed to organize, isolate, and delegate project infrastructure across multi-user environments.

In shared server deployments—such as enterprise network teams, service provider testbeds, universities, and training academies—multiple engineers or students operate against a single GNS3 controller. Resource Pools eliminate resource contention and provide granular Role-Based Access Control (RBAC) boundaries over who can allocate, view, and manage projects.

---

## 🏢 Why Resource Pools?

Prior to GNS3 3.1, projects existed in a flat namespace where all authenticated users shared the same global compute capacity without structural grouping or tenancy boundaries.

Resource Pools introduce:
* **Tenant Isolation:** Group related projects into dedicated operational boundaries (e.g., *Core-NetOps*, *SecOps-Sandbox*, *Class-2026-Lab*).
* **Scoped Project Allocation:** Control which users and teams have authorization to deploy topologies into specific infrastructure pools.
* **Granular RBAC:** Permissions are evaluated at the pool level, ensuring unprivileged users only see and interact with resources assigned to their authorized groups.
* **Safe Project Lifecycles:** Deleting a project cleanly dissociates all resource mappings, preventing orphaned records and cross-tenant privilege escalation.

---

## 🎯 Key Use Cases

### 1. Enterprise Multi-Tenancy
Large engineering organizations often run a shared high-capacity GNS3 server or cluster. By creating separate pools for different departments:
* **Network Operations (NetOps):** High-priority pool for mission-critical pre-deployment simulation.
* **Security Engineering (SecOps):** Dedicated pool for firewall, IPS, and zero-trust policy testing.
* **Quality Assurance (QA):** Ephemeral pool for automated topology fuzzing and CI/CD testing.

Engineers in SecOps cannot inadvertently allocate topologies into or tamper with NetOps infrastructure.

### 2. Academic & Certification Labs
Universities and training centers can partition a single physical GNS3 server across hundreds of students:
* Create a dedicated pool per cohort (e.g., *CCNA-Semester-1*, *CCNP-Enterprise-Lab*).
* Assign students to their respective User Groups.
* When students create their lab projects, they can only target their assigned semester pool.

### 3. Active Directory / LDAP Integration
Resource Pools integrate directly with GNS3's native directory authentication:
* Corporate Active Directory groups (e.g., `CN=Network-Engineers,OU=Groups,DC=example,DC=com`) map directly to GNS3 User Groups.
* Users automatically inherit access to the appropriate Resource Pools upon login via Just-In-Time (JIT) provisioning.

---

## 🔐 Permission Model & RBAC

Resource Pools enforce strict role separation via three core permissions:

| Permission | Scope | Description |
| :--- | :---: | :--- |
| **`Project.Allocate`** | Project / Pool | Required to associate a project into a target Resource Pool during creation or duplication. |
| **`Pool.Audit`** | Controller / Pool | Required to discover, list, and inspect pool details and assigned resource members. |
| **`SuperAdmin`** | Global | Complete administrative authority across all pools, projects, and users. |

### Scoped Pool Querying (`GET /v3/pools`)
To maintain zero-trust security in multi-tenant environments:
* **Superadmins:** Querying `GET /v3/pools` returns all pools configured across the controller.
* **Standard Users:** The API dynamically filters results. Users only receive pools where their user account or group memberships hold explicit read/allocate privileges. Background queries return clean scoped lists without raising permission-denied toasts.

---

## 🖥️ Using Resource Pools in the Web UI

### 1. Assigning a Pool During Project Creation
When creating a new project in the GNS3 Web UI:

1. Click **New Project** from the main dashboard or toolbar.
2. Enter the **Project Name**.
3. In the **Resource Pool** dropdown, select your target pool.
   * *Note: The dropdown displays only the pools your account is authorized to access.*
4. Click **Create**. The project is automatically initialized and bound to the chosen pool.

### 2. Assigning a Pool When Duplicating a Project
When saving a copy of an existing topology:

1. With the project open, navigate to **Project Settings** $\rightarrow$ **Save Project As** (or duplicate from the project list).
2. Enter the new project name.
3. Select the target **Resource Pool** for the duplicated topology.
4. Click **Save**. The duplicated topology is instantiated within the selected pool boundary.

### 3. Managing Pools and Resources
Administrators can manage pools through the Controller Management dashboard:

1. From the top navigation menu, select **Access Management** $\rightarrow$ **Pools**.
2. Click **Add Resource Pool** to create a new resource pool.
3. Click any pool in the list to open **Pool Details**, displaying:
   * Pool ID and configuration.
   * The list of assigned project resources.
   * Access to associate existing project resources or remove them from the pool.

---

## 📡 REST API Examples

Automated workflows, CI/CD pipelines, and Python automation scripts can manage pools directly via the GNS3 v3 Controller REST API:

### List Accessible Resource Pools
```bash
curl -X GET "http://controller.example.com:3080/v3/pools" \
  -H "Authorization: Bearer <access_token>"
```

### Associate a Project into a Pool
Associating a project into a pool uses an idempotent `PUT` endpoint:
```bash
curl -X PUT "http://controller.example.com:3080/v3/pools/<pool_id>/resources/<project_id>" \
  -H "Authorization: Bearer <access_token>"
```

### Remove a Project from a Pool
```bash
curl -X DELETE "http://controller.example.com:3080/v3/pools/<pool_id>/resources/<project_id>" \
  -H "Authorization: Bearer <access_token>"
```
