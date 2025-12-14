# Tenancy Schema Reference: `subscriptionPlans`

**Version:** 1.0.0
**Context:** Billing Service / Entitlement Engine
**Data Source:** `server-data/postgresql/tenancy/subscriptionPlans.json`
**Storage Engine:** PostgreSQL (Transactional - Source of Truth)

## 1\. Overview

The `subscriptionPlans.json` file is the **Catalog of Entitlements**. It defines the "Products" available for purchase or assignment within the platform. It does *not* store who has purchased what (that lives in the Tenant Registry); instead, it defines the *rules* of each tier.

**Architectural Purpose:**

  * **Quota Definition:** Defines hard limits (e.g., "Max 5 Tenants") that the Tenant Service enforces during resource creation.
  * **Feature Gating:** Provides the list of capability flags (e.g., `theme_editor`) used by the frontend to show/hide UI elements.
  * **Pricing Source:** Acts as the synchronization source for external payment gateways (Stripe/PayPal) to ensure product catalogs match.

---

## 2\. Data Structure

The dataset is an array of `SubscriptionPlan` objects.

**Canonical JSON:**

```json
[
  {
    "id": "tier_free",
    "name": "Community Free",
    "description": "For individuals just getting started.",
    "price": {
      "currency": "GBP",
      "amount": 0,
      "interval": "month"
    },
    "quotas": {
      "tenants": 1,
      "storageGB": 1,
      "membersPerTenant": 5
    },
    "features": []
  },
  {
    "id": "tier_business_pro",
    "name": "Business Professional",
    "description": "For growing companies.",
    "price": {
      "currency": "GBP",
      "amount": 49.99,
      "interval": "month"
    },
    "quotas": {
      "tenants": 10,
      "storageGB": 100,
      "membersPerTenant": 100
    },
    "features": [
      "company_manager",
      "priority_support",
      "analytics_advanced",
      "remove_branding"
    ]
  }
]
```

---

## 3\. Interfaces & Implementation

To consume this data in the `BillingRepository` or Pricing Page, the following TypeScript interfaces are used.

### Core Interface

```typescript
export interface ISubscriptionPlan {
  /** Unique Plan Identifier (Matches Stripe Product ID in Prod) */
  id: string;

  /** Display Name for the Pricing Page */
  name: string;

  /** Marketing description */
  description: string;

  /** Billing Details */
  price: IPriceConfig;

  /** Hard Resource Limits */
  quotas: IQuotaConfig;

  /** List of enabled capability flags */
  features: string[];
}
```

### Sub-Interfaces

```typescript
export interface IPriceConfig {
  currency: string; // ISO 4217 (GBP, USD)
  amount: number;   // Decimal amount (e.g. 9.99)
  interval: 'month' | 'year' | 'one_time';
}

export interface IQuotaConfig {
  /**
   * Maximum number of sub-tenants (Shops/Orgs) a user can create.
   * -1 indicates "Unlimited".
   */
  tenants: number;

  /** Max storage in Gigabytes */
  storageGB: number;

  /** Max users allowed per tenant */
  membersPerTenant: number;
}
```

---

## 4\. System Usage & Logic

### Read Path (Pricing Page)

1.  **Request:** Anonymous user visits `/pricing`.
2.  **Fetch:** Backend reads `subscriptionPlans.json`.
3.  **Render:** Returns the array to the frontend to generate the pricing table cards.

### Read Path (Enforcement)

1.  **Action:** User on "Free Tier" tries to create a 2nd Shop.
2.  **Lookup:**
      * Tenant Service looks up the User's Tenant.
      * Finds `provisioning.subscription.planId = "tier_free"`.
      * Loads "tier\_free" from `subscriptionPlans.json`.
3.  **Logic:**
      * Check: `currentShops (1) < quota.tenants (1)`?
      * Result: `False`.
4.  **Rejection:** Throws `QuotaExceededException` with a message "Upgrade to Developer Pro to create more shops."

### Write Path (System Updates)

  * **Updates:** This file is generally static and updated only during code deployments (CD). Changing a price here *requires* a synchronized update to the Stripe Product Catalog via a script or webhook.

---

## 5\. Developer Guide: Billing Logic

### 5.1 The "Unlimited" Pattern

We use `-1` to denote infinity in quotas.

  * **Code Pattern:**
    ```typescript
    const limit = plan.quotas.tenants;
    if (limit !== -1 && used >= limit) {
      throw new Error("Limit Reached");
    }
    ```

### 5.2 Feature Flags

Features are string keys that toggle UI elements.

  * `white_labeling`: Hides the "Powered by Platform" footer.
  * `theme_editor`: Enables the "Advanced" tab in the Theme Manager.
  * `api_access`: Generates API Keys in the User Settings.

### 5.3 User Guide: Changing Plans

1.  **View Plan:** Go to **Settings \> Billing** to see your current Plan and Usage bars.
2.  **Upgrade:** Click "Change Plan". The system compares your current usage against the *target* plan's quotas.
      * *If Usage \> Target Quota:* Upgrade allowed.
      * *If Usage \> Target Quota (Downgrade):* Action blocked. You must delete resources (e.g., delete 4 shops) before downgrading to the Free tier.

---

