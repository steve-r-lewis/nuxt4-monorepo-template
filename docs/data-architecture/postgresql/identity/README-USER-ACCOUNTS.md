# Identity Schema Reference: `userAccounts`

**Version:** 1.3.0
**Context:** Authentication Service / Security Operations
**Data Source:** `server-data/postgresql/identity/userAccounts.json`
**Storage Engine:** PostgreSQL (ACID Transactional)

## 1\. Overview

The `userAccounts.json` file is the **Identity Vault** of the platform. It is the most sensitive dataset in the system, containing the cryptographic proofs (hashes, salts, MFA secrets) and legal verification data (KYC, Age Assurance) required to authenticate a user.

**Architectural Rules:**

  * **Zero Trust:** This data is **never** sent to the frontend. The API returns a Session Token (JWT), never the Account Record.
  * **Immutability:** History arrays (`emailHistory`, `passwordHistory`, `phoneNumberHistory`) are append-only. Data is never overwritten, only superseded.
  * **Compliance Boundary:** This file is the "Source of Truth" for legal age verification and GDPR consent. It is distinct from the "Social Profile" (`userProfiles.json`).

---

## 2\. Data Structure

The dataset is an array of `UserAccount` objects.

**Canonical JSON:**

```json
{
  "id": "5f47a3b1d91a6c2588d4e9f1",
  "userName": "SuperUser001",
  "userNameHistory": [
    { "userName": "Admin001", "archivedAt": "2025-01-02T00:00:00Z" }
  ],
  "email": "superuser@holistic.clinic",
  "emailHistory": [
    {
      "email": "flyingweslhmansrl@gmail.com",
      "type": "primary",
      "archivedAt": "2025-01-01T00:00:00Z"
    }
  ],
  "phoneNumber": "+447700900000",
  "phoneNumberHistory": [],
  "recoveryEmail": "superuser@holistic.clinic",
  "recoveryPhoneNumber": "+447700900001",
  "federatedIdentities": [
    {
      "provider": "google",
      "providerId": "100...000",
      "email": "superuser@holistic.clinic",
      "linkedAt": "2025-01-01T00:00:00Z"
    }
  ],
  "passwordHash": "argon2id$v=19$m=65536,t=3,p=4$salt$hash_placeholder",
  "passwordHistory": [],
  "compliance": {
    "ageVerification": {
      "status": "verified",
      "verifiedAt": "2025-01-01T00:00:00Z",
      "method": "government_id",
      "provider": "yoti",
      "assuranceLevel": "high",
      "minAgeMet": 18
    },
    "kyc": {
      "status": "verified",
      "reviewedBy": "system",
      "reviewedAt": "2025-01-01T00:00:00Z"
    },
    "gdpr": {
      "consentVersion": "v2.1",
      "dataExportRequests": [],
      "deletionRequests": []
    }
  },
  "mfa": {
    "totp": {
      "enabled": true,
      "issuer": "Holistic Clinic",
      "digits": 6,
      "enrolledAt": "2025-01-01T00:00:00Z",
      "secret": "JBSWY3DPEHPK3PXP"
    },
    "backupCodes": {
      "enabled": true,
      "remainingCodes": 8,
      "generatedAt": "2025-01-01T00:00:00Z",
      "codes": ["$argon2id$v=19$...", "$argon2id$v=19$..."]
    },
    "pushNotification": { "enabled": false, "provider": null, "enrolledAt": null },
    "otp": {
      "email": { "enabled": true, "address": "superuser@holistic.clinic", "isVerified": true },
      "sms": { "enabled": false, "phoneNumber": null, "isVerified": false }
    },
    "securityKey": { "enabled": false, "keyNames": [], "enrolledAt": null },
    "biometrics": {
      "face": { "enabled": false, "provider": null, "enrolledAt": null },
      "finger": { "enabled": false, "provider": null, "enrolledAt": null },
      "iris": { "enabled": false, "provider": null, "enrolledAt": null }
    },
    "phoneCall": { "enabled": false, "phoneNumber": null, "enrolledAt": null }
  },
  "security": {
    "isVerified": true,
    "failedLoginAttempts": 0,
    "lockoutExpiresAt": null,
    "termsAcceptedAt": "2025-01-01T00:00:00Z",
    "lastLoginAt": "2025-01-05T00:00:00Z",
    "lastPasswordChangeAt": "2025-01-01T00:00:00Z"
  },
  "status": "active",
  "createdAt": "2025-01-01T00:00:00Z",
  "lastModifiedAt": "2025-01-01T00:00:00Z"
}
```

---

## 3\. Interfaces & Implementation

To consume this data in the `AuthRepository` or Security Service, the following TypeScript interfaces are used.

### Core Interface

```typescript
export interface IUserAccount {
  /** Unique Immutable ID (UUIDv4) */
  id: string;
  
  /** Unique Username (Mutable with History) */
  userName: string;
  userNameHistory: IHistoryRecord<string>[];
  
  /** Primary Login Email */
  email: string;
  emailHistory: IContactHistoryRecord[];
  
  /** Primary Contact Phone (E.164) */
  phoneNumber: string | null;
  phoneNumberHistory: IContactHistoryRecord[];
  
  /** Verified Recovery Channels */
  recoveryEmail: string | null;
  recoveryPhoneNumber: string | null;
  
  /** Social Logins (OIDC) */
  federatedIdentities: IFederatedIdentity[];
  
  /** Argon2id Hash String */
  passwordHash: string;
  passwordHistory: IHistoryRecord<string>[];
  
  /** Legal & Regulatory Status */
  compliance: IComplianceRecord;
  
  /** Multi-Factor Authentication Config */
  mfa: IMfaConfiguration;
  
  /** Security State (Locks, Verification) */
  security: ISecurityContext;
  
  /** Account Lifecycle State */
  status: 'active' | 'suspended' | 'pending' | 'locked';
  
  createdAt: string;
  lastModifiedAt: string;
}
```

### Key Sub-Interfaces

```typescript
export interface IComplianceRecord {
  ageVerification: {
    status: 'verified' | 'unverified' | 'pending' | 'failed';
    verifiedAt: string | null;
    method: 'government_id' | 'credit_card' | 'face_estimation' | 'open_banking' | null;
    provider: string | null; // e.g., 'yoti', 'stripe_identity'
    assuranceLevel: 'none' | 'low' | 'medium' | 'high';
    minAgeMet: number | null;
  };
  kyc: {
    status: 'verified' | 'unverified' | 'pending';
    reviewedBy: string | null; // 'system' or admin ID
    reviewedAt: string | null;
  };
  gdpr: {
    consentVersion: string; // e.g. "v2.1"
    dataExportRequests: string[];
    deletionRequests: string[];
  };
}

export interface IMfaConfiguration {
  totp: {
    enabled: boolean;
    issuer: string | null;
    digits: number;
    enrolledAt: string | null;
    secret?: string; // Encrypted Base32
  };
  backupCodes: {
    enabled: boolean;
    remainingCodes: number;
    generatedAt: string | null;
    codes?: string[]; // Hashed (Argon2id)
  };
  // ... other methods (push, otp, securityKey, biometrics, phoneCall)
}
```

---

## 4\. System Usage & Logic

### Read Path (Login)

1.  **Request:** User submits credentials via `POST /api/auth/login`.
2.  **Fetch:** Backend retrieves the record using `email` from `postgresql/identity/userAccounts.json`.
3.  **Authentication:**
      * **Password:** Verifies input against `passwordHash` (Argon2id).
      * **Status Check:** Ensures `status === 'active'` and `security.lockoutExpiresAt` is null/past.
4.  **MFA Challenge:**
      * If `mfa.totp.enabled` is true, the system challenges the user.
      * Verification uses `mfa.totp.secret` to validate the Time-Based One-Time Password.
5.  **Success:** Updates `security.lastLoginAt` and resets `security.failedLoginAttempts`.

### Write Path (Account Recovery)

1.  **Trigger:** User clicks "Forgot Password" or "Lost Device".
2.  **Verification:** Backend sends a code to `recoveryEmail` or `recoveryPhoneNumber`.
3.  **Reset:**
      * User submits new password.
      * System pushes *current* hash to `passwordHistory`.
      * System writes *new* hash to `passwordHash`.
      * System logs event `auth.recovery.success` to Audit Logs.

---

## 5\. Developer Guide: Security Standards

### 5.1 Handling Secrets

  * **Password Hashing:** We use **Argon2id**. Do not implement your own crypto. Use the `authService.verifyPassword()` helper.
  * **MFA Secrets:** The `mfa.totp.secret` is stored as a Base32 string. In production, this field is encrypted at rest using AES-256.
  * **Backup Codes:** These are **hashed** immediately upon generation. We treat them exactly like passwords. We cannot "show" a user their backup codes after the initial creation screen.

### 5.2 Mock vs. Production

  * **Mock Environment:**
      * Hashes may contain `_placeholder`. The mock repository interprets this as "password is 'password'".
      * MFA Secrets may be plain text strings (e.g., `JBSWY3...`).
  * **Production Environment:**
      * Hashes must be valid PHC strings generated by the native Argon2 library.
      * MFA Secrets must be encrypted before writing to JSON/DB.

### 5.3 User/Admin Guide: Troubleshooting

1.  **User Locked Out:**
      * Check `security.lockoutExpiresAt`. If set, the account is temporarily frozen due to brute force attempts.
      * *Action:* Admin can manually set this field to `null` to unlock immediately.
2.  **MFA Reset:**
      * If a user loses their device, an Admin must set `mfa.totp.enabled` to `false` and `mfa.totp.secret` to `null`.
      * *Note:* This forces the user to re-enroll on next login.
3.  **Age Verification Failure:**
      * Check `compliance.ageVerification.status`. If `failed`, review the `provider` logs (Yoti/Stripe) referenced in the audit trail.

---

