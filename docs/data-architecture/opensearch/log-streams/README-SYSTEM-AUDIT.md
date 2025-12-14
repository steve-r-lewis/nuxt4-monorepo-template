# Audit Schema Reference: `system_audit`

**Version:** 1.0.0
**Context:** Security Operations Center (SOC) / Observability
**Data Source:** `server-data/opensearch/log-streams/systemAudit.json`
**Storage Engine:** OpenSearch (Search Engine / Log Aggregator)

## 1\. Overview

The `systemAudit.json` file serves as the **Immutable Security Ledger** for the platform. It records every significant action taken by users or the system itself.

**Architectural Purpose:**

  * **Compliance:** Meets logging requirements for NIST SP 800-53 (AU-2) and GDPR (Article 30).
  * **Forensics:** Provides the timeline needed to investigate incidents ("Who deleted the tenant at 3 AM?").
  * **Monitoring:** Events are ingested by the SIEM (Security Information and Event Management) system to trigger alerts for high-risk activities.

---

## 2\. Data Structure

The dataset is an append-only array of `AuditLogEntry` objects.

**Canonical JSON:**

```json
[
  {
    "id": "log_1001",
    "timestamp": "2025-01-09T12:00:01Z",
    "actorId": "5f47a3b1d91a6c2588d4e9f1",
    "actorIp": "192.168.1.1",
    "action": "authentication.login.success",
    "resourceId": "5f47a3b1d91a6c2588d4e9f1",
    "resourceType": "user_account",
    "context": {
      "userAgent": "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7)",
      "method": "password_mfa"
    },
    "riskLevel": "low"
  },
  {
    "id": "log_1004",
    "timestamp": "2025-01-02T09:00:00Z",
    "actorId": "9876543210fedcba98765432",
    "actorIp": "172.16.0.1",
    "action": "tenant.create",
    "resourceId": "aaaaaaaaaaaaaaaaaaaaaaaa",
    "resourceType": "tenant",
    "context": {
      "tenantType": "company",
      "plan": "tier_business_pro"
    },
    "riskLevel": "high"
  }
]
```

---

## 3\. Interfaces & Implementation

To consume this data in the `AuditService` or Admin Dashboard, the following TypeScript interfaces are used.

### Core Interface

```typescript
export interface IAuditLogEntry {
  /** Unique Log ID (ULID preferred for sorting) */
  id: string;
  
  /** ISO 8601 Timestamp of the event */
  timestamp: string;
  
  /** User ID who performed the action (or 'system') */
  actorId: string;
  
  /** Origin IP address */
  actorIp: string;
  
  /** The specific event verb (domain.action.outcome) */
  action: AuditAction;
  
  /** ID of the object being acted upon */
  resourceId: string;
  
  /** Type of the object */
  resourceType: 'user_account' | 'user_profile' | 'tenant' | 'billing_invoice';
  
  /** Flexible metadata about the event */
  context: Record<string, any>;
  
  /** Severity for alerting */
  riskLevel: 'low' | 'medium' | 'high' | 'critical';
  
  /** Optional: Diff of changes */
  changes?: {
    field: string;
    oldValue: any;
    newValue: any;
  };
}

export type AuditAction = 
  | 'auth.login.success'
  | 'auth.login.fail'
  | 'auth.logout'
  | 'tenant.create'
  | 'tenant.delete'
  | 'profile.update'
  | 'social.block'
  | 'billing.payment.fail';
```

---

## 4\. System Usage & Logic

### Write Path (Logging an Event)

1.  **Event Occurs:** User changes their password.
2.  **Capture:** The `AuthService` creates a log payload.
3.  **Transport:**
      * *Mock:* Appends to `systemAudit.json` directly.
      * *Production:* Writes to `stdout`. FluentBit picks it up and ships it to OpenSearch.
4.  **Indexing:** OpenSearch indexes the JSON for fast searching.

### Read Path (Security Audit)

1.  **Investigate:** An admin searches for "All actions by User X".
2.  **Query:** Backend converts this to an OpenSearch DSL Query (`term: { actorId: "..." }`).
3.  **Response:** Returns a paginated list of matching log entries.

---

## 5\. Developer Guide: Audit Standards

### 5.1 Naming Conventions

Use **dot-notation** for actions: `domain.entity.verb`.

  * **Bad:** `user_logged_in`, `createTenant`
  * **Good:** `auth.session.create`, `tenant.lifecycle.create`

### 5.2 What to Log (and NOT Log)

  * **DO Log:**
      * Authentication events (Success & Failure).
      * Authorization failures (Access Denied).
      * Data modifications (Create, Update, Delete).
      * Use of privileged functions (Admin actions).
  * **DO NOT Log:**
      * Passwords or Secrets (even hashed).
      * Full PII in the `context` object (store IDs instead).
      * Session tokens.

### 5.3 User Guide: Using the Audit Log

1.  **Access:** Navigate to **Admin Panel \> System Logs**.
2.  **Filter:** Use the "Actor" filter to trace a specific user's journey.
3.  **Alerts:** Filter by `riskLevel: critical` to see immediate threats (e.g., mass deletion attempts).
4.  **Export:** Click "Export CSV" to download the logs for external compliance auditors.

---
