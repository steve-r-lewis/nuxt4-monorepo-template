# Tenancy Schema Reference: `tenant_aggregate`

**Version:** 2.0.0
**Context:** Tenant Service / Dashboard Read-Layer (CQRS)
**Data Source:** `server-data/couchdb/tenant-aggregates/{tenantId}.json`
**Storage Engine:** CouchDB (Document Store)

## 1\. Overview

The `tenant_aggregate` files represent the **Read Model** for a specific workspace (Tenant). Instead of forcing the frontend to perform expensive SQL joins at runtime (e.g., joining `Tenants` table + `Settings` table + `Members` table + `Subscriptions` table), the backend pre-assembles this data into a single, optimized JSON document.

**Architectural Purpose:**

  * **Instant Dashboards:** The frontend can render the entire dashboard state with a single `GET /api/tenant/:id` request.
  * **Billing Isolation:** Each file contains its own `provisioning` block, defining exactly what resources this specific tenant is allowed to consume.
  * **Separation:** By storing these as individual files (rather than one giant array), we avoid lock contention and allow infinite horizontal scalability.

-----

## 2\. Data Structure

The dataset is a single `TenantAggregate` object.

**Canonical JSON (Example: System Owner's Personal Scope):**

```json
{
  "id": "5f47a3b1d91a6c2588d4e9f1",
  "ownerId": "5f47a3b1d91a6c2588d4e9f1",
  "parentId": null,
  "tenantType": "personal",
  "displayName": "System Owner Personal Scope",
  "description": "Personal workspace for System Owner",
  "settings": {
    "currency": "GBP",
    "timezone": "Europe/London",
    "locale": "en-GB"
  },
  "themeId": "",
  "provisioning": {
    "strategy": "self",
    "subscription": {
      "planId": "tier_enterprise_unlimited",
      "status": "active",
      "billingPeriodStart": "2025-01-01T00:00:00Z",
      "billingPeriodEnd": "2099-12-31T23:59:59Z"
    },
    "quotas": {
      "maxTenants": -1,
      "usedTenants": 5,
      "maxStorageGB": -1,
      "usedStorageGB": 1024
    }
  },
  "membersList": [
    {
      "userId": "5f47a3b1d91a6c2588d4e9f1",
      "status": "active",
      "joinedAt": "2025-01-01T00:00:00Z",
      "roles": ["owner"],
      "permissionsOverride": []
    }
  ],
  "invitedList": []
}
```

-----

## 3\. Interfaces & Implementation

To consume this data in the `TenantRepository` or Frontend Dashboard, the following TypeScript interfaces are used.

### Core Interface

```typescript
export interface ITenantAggregate {
  /** Unique UUID of the tenant. For UPTs, matches userId. */
  id: string;
  
  /** The user who legally owns the data */
  ownerId: string;
  
  /** If this is a Sub-Tenant (Shop), points to the Parent (Company) */
  parentId: string | null;
  
  /** Discriminator: 'personal' | 'organisation' | 'company' | 'shop' */
  tenantType: string;
  
  /** UI Label */
  displayName: string;
  description: string;
  
  /** Configuration */
  settings: ITenantSettings;
  
  /** ID of the active Visual Theme (references /cms/themes/) */
  themeId: string;
  
  /** Billing Logic */
  provisioning: IProvisioningConfig;
  
  /** Active Users */
  membersList: ITenantMember[];
  
  /** Pending Invites */
  invitedList: ITenantInvite[];
}
```

### Sub-Interfaces

```typescript
export interface ITenantSettings {
  currency: string;      // ISO 4217 (GBP, USD)
  timezone: string;      // IANA (Europe/London)
  locale: string;        // BCP 47 (en-GB)
  publicAccess?: boolean; // For Shops/Orgs
  // ... arbitrary key-values allowed
}

export interface IProvisioningConfig {
  /** * 'self' = I pay for myself.
   * 'inherit_parent' = I consume my parent's quota.
   * 'inherit_owner' = I consume my owner's personal quota.
   */
  strategy: 'self' | 'inherit_parent' | 'inherit_owner';
  
  /** Present only if strategy === 'self' */
  subscription?: {
    planId: string; // References subscriptionPlans.json
    status: 'active' | 'past_due' | 'cancelled';
    billingPeriodStart: string;
    billingPeriodEnd: string | null;
  };
  
  /** Hard limits enforced by the backend */
  quotas?: {
    maxTenants: number;   // -1 = Unlimited
    usedTenants: number;
    maxStorageGB: number;
    usedStorageGB: number;
  };
  
  /** Cost weight if inheriting (e.g. 1 shop = 1 unit) */
  usageWeight?: number; 
}

export interface ITenantMember {
  userId: string;
  status: 'active' | 'suspended';
  joinedAt: string;
  roles: string[]; // References platformPolicies.json (e.g. 'role_editor')
  permissionsOverride: string[]; // Specific resource:verb grants
}
```

-----

## 4\. System Usage & Logic

### Read Path (Dashboard Load)

1.  **Request:** `GET /api/tenant/current`.
2.  **Resolution:** The backend identifies the tenant ID from the `X-Tenant-ID` header (or defaults to the user's UPT).
3.  **Fetch:** Reads the corresponding JSON file from `couchdb/tenant-aggregates/`.
4.  **Enrichment:** The service may fetch the `themeId` content from the CMS service to inject CSS variables into the response.

### Write Path (Adding a Member)

1.  **Action:** Admin clicks "Invite User".
2.  **Transaction:**
      * Validates the invitee exists (or creates a placeholder).
      * Updates `invitedList` in the JSON file.
      * Sends an email via the Notification Service.
3.  **Acceptance:** When the user accepts:
      * Moves record from `invitedList` to `membersList`.
      * Increments `provisioning.quotas.usedMembers` (if applicable).

-----

## 5\. Developer Guide: Tenancy Logic

### 5.1 The "User Private Tenant" (UPT) Pattern

Every user in the system has a **Personal Scope**.

  * **ID Symmetry:** If User ID is `user_123`, their Personal Tenant ID is also `user_123`.
  * **Purpose:** This is where their personal billing plan lives. Even if they create 5 companies, the billing relationship is often tied to this root UPT (`provisioning.strategy: 'inherit_owner'`).

### 5.2 Handling Quotas

Before performing any resource-heavy action (Create Shop, Upload Video), you must check the **Billing Context**.

1.  Check `provisioning.strategy`.
2.  If `self`: Check `quotas` in *this* file.
3.  If `inherit_parent`: Load the `parentId` file and check *its* quotas.
4.  If `inherit_owner`: Load the `ownerId` file (UPT) and check *its* quotas.

### 5.3 User Guide: Settings Management

1.  **General:** Update `displayName` and `description` to change how the workspace appears in the sidebar.
2.  **Localization:** Changing `settings.currency` affects all generated invoices and product prices.
3.  **Theme:** Selecting a theme updates `themeId`. This change propagates to all members of the tenant immediately.

---
