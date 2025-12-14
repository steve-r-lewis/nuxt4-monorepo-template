# IAM Schema Reference: `platformPolicies` (Roles)

**Version:** 1.0.0
**Context:** Identity & Access Management (IAM) / Authorization Service
**Data Source:** `server-data/postgresql/iam/roles.json` (Note: File name may be `platformPolicies.json` in legacy contexts)
**Storage Engine:** PostgreSQL (Transactional - Source of Truth)

## 1\. Overview

The `platformPolicies.json` file serves as the **Role Definition Registry** for the platform. While `permissions.json` defines *what* actions exist, this file defines *who* can perform them by grouping permissions into named **Roles**.

**Architectural Purpose:**

  * **Role-Based Access Control (RBAC):** Assigns sets of permissions to users via roles (e.g., "Tenant Admin").
  * **Attribute-Based Access Control (ABAC) Support:** The `isOwnerRole` flag triggers dynamic logic in the codebase to check resource ownership at runtime.
  * **Inheritance:** Supports role hierarchies (e.g., "Owner" inherits all rights from "Admin"), reducing duplication and simplifying management.

---

## 2\. Data Structure

The dataset is an array of `RoleDefinition` objects.

**Canonical JSON:**

```json
[
  {
    "id": "role_system_owner",
    "name": "System Owner",
    "description": "Platform Root User. Has access to everything.",
    "isSystem": true,
    "inherits": [],
    "permissions": ["*"]
  },
  {
    "id": "role_tenant_owner",
    "name": "Tenant Owner",
    "description": "Full control over a specific tenant.",
    "isSystem": false,
    "isOwnerRole": true,
    "inherits": ["role_tenant_admin"],
    "permissions": [
      "tenant:delete",
      "tenant:transfer",
      "billing:manage"
    ]
  },
  {
    "id": "role_tenant_admin",
    "name": "Tenant Administrator",
    "description": "Can manage settings and staff, but cannot delete the workspace.",
    "isSystem": false,
    "inherits": ["role_member_manager", "role_editor"],
    "permissions": [
      "tenant:update"
    ]
  }
]
```

---

## 3\. Interfaces & Implementation

To consume this data in the `PolicyRepository` or IAM Service, the following TypeScript interfaces are used.

### Core Interface

```typescript
export interface IRoleDefinition {
  /** Unique Identifier (e.g., 'role_tenant_admin') */
  id: string;

  /** Human-readable Display Name */
  name: string;

  /** Description of the role's purpose */
  description: string;

  /**
   * If true, this is a built-in platform role that cannot be deleted or modified.
   * If false, it may be a custom role created by a tenant.
   */
  isSystem: boolean;

  /**
   * If true, triggers ABAC logic.
   * The backend will strictly enforce that the user.id matches the resource.ownerId
   * before granting the permissions associated with this role.
   */
  isOwnerRole?: boolean;

  /**
   * List of other Role IDs to inherit permissions from.
   * Recursive resolution is performed at runtime.
   */
  inherits: string[];

  /**
   * Explicit list of permission IDs (from platformPermissions.json) granted to this role.
   * Supports wildcard "*" for superusers.
   */
  permissions: string[];
}
```

---

## 4\. System Usage & Logic

### Read Path (Resolving Permissions)

1.  **Request:** API receives a request to `DELETE /api/tenant/123`.
2.  **Context:** The middleware identifies the user has the role `role_tenant_owner`.
3.  **Expansion:** The IAM Service loads `role_tenant_owner` from `platformPolicies.json`.
      * It adds explicit permissions: `tenant:delete`, `billing:manage`.
      * It detects `inherits: ["role_tenant_admin"]`.
      * **Recursion:** It loads `role_tenant_admin` and adds its permissions (`tenant:update`).
      * **Recursion:** It continues down the chain (Editor, Viewer) until no inheritance remains.
4.  **Enforcement:**
      * **RBAC Check:** Is `tenant:delete` in the expanded list? **Yes.**
      * **ABAC Check:** Does the role have `isOwnerRole: true`? **Yes.**
      * **Logic:** Does `tenant.ownerId === user.id`? **Yes.**
5.  **Result:** Access Granted.

### Write Path (Role Management - Future)

  * **Custom Roles:** Future features will allow Tenant Admins to create roles. These would be stored in the Tenant's specific data file (e.g., `couchdb/tenant-aggregates/{id}.json`) under a `customRoles` array, following this same schema, rather than modifying this global system file.

---

## 5\. Developer Guide: Role Management

### 5.1 System Roles vs. Custom Roles

  * **System Roles (`isSystem: true`):** Hard-coded into the platform. These define the baseline hierarchy (Owner -\> Admin -\> Editor -\> Viewer). **Do not modify these unless refactoring the core security model.**
  * **Custom Roles:** Not currently stored in this file. This file is strictly for global definitions.

### 5.2 Inheritance Best Practices

  * **Avoid Cycles:** Never allow Role A to inherit from Role B if Role B inherits from Role A. The resolution logic should include a cycle detector to prevent infinite loops.
  * **Granularity:** Define base roles (like `role_viewer`) with minimal read-only access. Build up more complex roles by inheriting from these bases rather than re-listing every permission.

### 5.3 The `isOwnerRole` Flag

This is a critical security feature.

  * **Usage:** Apply only to roles that imply legal ownership (e.g., `role_tenant_owner`).
  * **Effect:** It tells the authorization engine: "Don't just check the list; check the database record too."
  * **Risk:** If you remove this flag from `role_tenant_owner`, any user assigned that role could potentially delete *other* users' resources if the ID check is bypassed.

### 5.4 User Guide: Understanding Roles

1.  **System Owner:** God-mode. Can see and do anything across the entire installation.
2.  **Tenant Owner:** The "CEO" of a workspace. Can manage billing and delete the workspace.
3.  **Tenant Admin:** The "Manager". Can invite staff and change settings but cannot destroy the business (delete tenant).
4.  **Editor:** Can create and publish content.
5.  **Viewer:** Read-only access.

---

