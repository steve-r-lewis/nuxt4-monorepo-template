# Tenancy Schema Reference: `tenantRegistry`

**Version:** 1.0.0
**Context:** Tenant Service / Resource Hierarchy
**Data Source:** `server-data/postgresql/tenancy/tenantRegistry.json`
**Storage Engine:** PostgreSQL (Transactional - Source of Truth)

## 1\. Overview

The `tenantRegistry.json` file serves as the **Hierarchical Skeleton** of the platform. It is a strict relational table that defines *existence* and *ownership*. It answers the questions: "Does this tenant exist?", "Who owns it?", and "Is it a child of another tenant?"

**Architectural Purpose:**

  * **Referential Integrity:** Acts as the foreign key target for all data scoped to a workspace. Every invoice, product, and permission references an `id` from this file.
  * **Hierarchy Definition:** Defines the parent/child relationships (e.g., Company -\> Shop) necessary for billing inheritance and permission cascading.
  * **UPT Enforcement:** Maintains the "User Private Tenant" (UPT) pattern, ensuring every user has a default personal scope that mirrors their Identity ID.

**Distinction from Aggregates:**
This file is the **Transactional Write Model**. It is lightweight and relational. The heavy configuration data (themes, specific settings, member lists) lives in the **Read Model** (CouchDB `tenant_aggregates/`), which allows for fast dashboard loading.

---

## 2\. Data Structure

The dataset is an array of `TenantRegistryEntry` objects.

**Canonical JSON:**

```json
[
  {
    "id": "5f47a3b1d91a6c2588d4e9f1",
    "type": "personal",
    "name": "System Owner Personal Scope",
    "slug": "system-owner-personal",
    "ownerId": "5f47a3b1d91a6c2588d4e9f1",
    "parentId": null,
    "status": "active",
    "createdAt": "2025-01-01T00:00:00Z"
  },
  {
    "id": "bbbbbbbbbbbbbbbbbbbbbbbb",
    "type": "shop",
    "name": "Acme Corp Shop",
    "slug": "acme-shop",
    "ownerId": "9876543210fedcba98765432",
    "parentId": "aaaaaaaaaaaaaaaaaaaaaaaa",
    "status": "active",
    "createdAt": "2025-01-02T00:00:00Z"
  }
]
```

---

## 3\. Interfaces & Implementation

To consume this data in the `TenantRepository` or Hierarchy Service, the following TypeScript interfaces are used.

### Core Interface

```typescript
export interface ITenantRegistryEntry {
  /** * Unique Tenant ID (UUID). 
   * For 'personal' type, this MUST match the ownerId.
   */
  id: string;

  /** * Discriminator for business logic.
   * - personal: 1:1 mapping with a user.
   * - organisation: Standalone group (Club/Association).
   * - company: A legal business entity (can have children).
   * - shop: A child entity (must have a parent).
   */
  type: 'personal' | 'organisation' | 'company' | 'shop';

  /** Display Name */
  name: string;

  /** * URL-safe identifier for subdomains or routing.
   * Regex: /^[a-z0-9]+(?:-[a-z0-9]+)*$/
   * Unique Constraint: Must be unique globally.
   */
  slug: string;

  /** The User ID of the legal owner (References userAccounts.json) */
  ownerId: string;

  /** * If not null, this tenant inherits billing/policies from the parent.
   * References another 'id' in this file.
   */
  parentId: string | null;

  /** Lifecycle state */
  status: 'active' | 'suspended' | 'archived' | 'pending_deletion';

  /** ISO 8601 Timestamp */
  createdAt: string;
}
```

---

## 4\. System Usage & Logic

### Read Path (Routing)

1.  **Request:** Incoming request to `https://acme-shop.platform.com/...`.
2.  **Resolution:** The router queries `tenantRegistry.json` for `slug === 'acme-shop'`.
3.  **Result:** Returns the Tenant ID (`bbbb...`).
4.  **Context:** The application uses this ID to load the heavy configuration from `couchdb/tenant-aggregates/bbbb....json`.

### Write Path (Creating a Business)

1.  **Action:** User clicks "Create Company".
2.  **Validation:**
      * Check `slug` uniqueness against the registry.
      * Check `subscriptionPlans.json` to ensure the User's UPT has quota for a new company.
3.  **Transaction:**
      * Insert record into `tenantRegistry.json`.
      * Create corresponding `tenant_aggregate` in CouchDB.
      * Assign `role_tenant_owner` to the creator in `iam/`.

### Write Path (Hierarchy Enforcement)

  * **Creating a Shop:** Requires a valid `parentId`. The system validates that the referenced parent exists and is of type `company` or `organisation`. A `personal` tenant cannot have children.

---

## 5\. Developer Guide: Hierarchy Logic

### 5.1 The "User Private Tenant" (UPT) Pattern

Every user registered in the system is automatically assigned a **Personal Scope**.

  * **Rule:** `id` === `ownerId`.
  * **Implication:** When a user logs in, they land in their UPT context by default. This is where their personal billing subscription lives.
  * **Integrity:** You cannot delete a UPT unless you delete the User Account.

### 5.2 Inheritance Strategy

When resolving billing or permissions for a Child Tenant (e.g., a Shop):

1.  **Billing:** If the Shop's provisioning strategy (in CouchDB) is `inherit_parent`, the system uses `parentId` from this registry to find the paying entity.
2.  **Logic:** `getBillingContext(shopId)` -\> lookup Registry -\> `parentId` -\> `companyId` -\> Check Company's Subscription.

### 5.3 Slug Management

  * **Mutability:** Slugs can be changed, but it breaks public links.
  * **Reservation:** System slugs (e.g., `admin`, `system`, `dashboard`) are blacklisted in the code to prevent routing conflicts.

### 5.4 User Guide: Workspaces

1.  **Context Switching:** The "Tenant Switcher" in the top-left of the UI lists all tenants where `ownerId === currentUser.id` OR where the user is a member.
2.  **Creating Resources:**
      * **New Organization:** Creates a root-level tenant. Billing is separate.
      * **New Shop:** Must be created *inside* an existing Organization/Company. Billing is shared.
3.  **Transferring Ownership:** Changing the `ownerId` in the settings triggers an update to this registry file. The new owner must accept the transfer via an email flow (mocked via Valkey tokens).

---
