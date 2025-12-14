# IAM Schema Reference: `permissions`

**Version:** 1.0.0
**Context:** Identity & Access Management (IAM) / Authorization Service
**Data Source:** `server-data/postgresql/iam/permissions.json`
**Storage Engine:** PostgreSQL (Transactional - Source of Truth)

## 1\. Overview

The `permissions.json` file serves as the **Master Catalog of Capabilities** for the entire platform. It defines *what* actions are possible within the system (e.g., "Create Tenant", "Publish Content"). It does *not* assign these rights to users (that happens in `roles.json`); it strictly defines the menu of available actions.

**Architectural Purpose:**

  * **Security Boundary:** Code components check these string identifiers (`tenant:delete`) to enforce access control.
  * **Audit Metadata:** Every permission carries a `risk` level ("Low", "Critical"), allowing the Audit Service to automatically flag dangerous actions.
  * **UI Generation:** The frontend uses this file to render the "Custom Role Builder" interface, grouping permissions by domain for usability.

---

## 2\. Data Structure

The dataset is an array of `PermissionDomain` objects, grouping related actions together.

**Canonical JSON:**

```json
[
  {
    "domain": "system",
    "description": "Global platform settings",
    "permissions": [
      { "id": "system:root", "name": "Superuser Access", "risk": "critical" },
      { "id": "system:audit_log", "name": "View Security Logs", "risk": "medium" }
    ]
  },
  {
    "domain": "tenancy",
    "description": "Workspace management",
    "permissions": [
      { "id": "tenant:create", "name": "Create New Tenant", "risk": "high" },
      { "id": "tenant:delete", "name": "Delete Tenant", "risk": "critical" }
    ]
  }
]
```

---

## 3\. Interfaces & Implementation

To consume this data in the `PolicyRepository` or IAM Service, the following TypeScript interfaces are used.

### Core Interface

```typescript
export interface IPermissionDomain {
  /** The namespace key (e.g. 'billing', 'content') */
  domain: string;
  
  /** User-friendly description for the admin UI */
  description: string;
  
  /** The list of atomic actions available in this domain */
  permissions: IPermissionDefinition[];
}

export interface IPermissionDefinition {
  /** * The capability identifier used in code guards.
   * Format: "{resource}:{verb}" 
   * Example: "billing:manage"
   */
  id: string;
  
  /** Human-readable label */
  name: string;
  
  /** * Security impact level.
   * Used to trigger Step-Up Auth or Audit Alerts.
   */
  risk: 'low' | 'medium' | 'high' | 'critical';
}
```

---

## 4\. System Usage & Logic

### Read Path (Enforcement)

1.  **Request:** User clicks "Delete Workspace".
2.  **Guard:** The API Middleware intercepts the request.
      * Checks route metadata: `@RequirePermission('tenant:delete')`.
3.  **Resolution:**
      * Fetches the user's Roles from `userAccounts.json`.
      * Expands Role Inheritance using `platformPolicies.json`.
      * Checks if `tenant:delete` is in the final set.
4.  **Audit:** If the permission has `risk: critical`, the system logs a high-priority event to OpenSearch.

### Write Path (System Updates)

1.  **New Feature:** A developer adds a "AI Assistant" feature.
2.  **Registration:** They must add `ai:invoke` to this file.
3.  **Deployment:** On server startup, the IAM Service caches this list. If code references a permission ID *not* in this file, the service throws a "Configuration Error".

---

## 5\. Developer Guide: Managing Permissions

### 5.1 Naming Convention (Resource:Verb)

We follow a strict naming standard to prevent collisions.

  * **Resource:** Singular noun (`tenant`, `user`, `order`).
  * **Verb:** Standard CRUDL set (`create`, `read`, `update`, `delete`, `list`) plus specific actions (`publish`, `archive`, `invite`).
  * **Example:** `order:refund`, `file:upload`.

### 5.2 Risk Levels

  * **Low:** Read-only actions (View Profile).
  * **Medium:** Standard write actions (Edit Bio, Post Comment).
  * **High:** Destructive or Sensitive actions (Ban User, Refund Order).
  * **Critical:** Irreversible or Global actions (Delete Tenant, Export Database). *Requires Re-Authentication.*

### 5.3 User Guide: Custom Roles

1.  **Access:** Go to **Settings \> Roles & Permissions**.
2.  **Create:** Click "Create Custom Role".
3.  **Select:** The UI displays the Domains defined in this file (System, Tenancy, Billing).
4.  **Grant:** Check the boxes next to the specific capabilities you want to grant (e.g., "View Invoices", "Invite Users").
5.  **Save:** Assign this new role to your team members.

---
