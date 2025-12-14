This is the formal technical documentation for the **Identity Data Layer**. It is written in Markdown, ready to be dropped into your project's `docs/` directory or a developer portal (like VitePress or Docusaurus).

-----

# Identity Schema Reference: `userAccounts`

**Version:** 1.0.0 (Platinum Standard)
**Compliance Level:** NIST SP 800-63B, OWASP ASVS 4.0, GDPR
**Data Source:** `server-data/authentication/user-account/userAccounts.json`

## 1\. Overview

The `userAccounts` dataset acts as the **Identity Vault** for the platform. It is strictly scoped to **Authentication (AuthN)** and **Security Audit** data. It contains the "Secrets" and "State" required to prove a user is who they claim to be.

**Architectural Rules:**

  * **Zero Leakage:** This data is **never** exposed directly to the client frontend.
  * **Separation of Concerns:** It contains NO profile data (bio, preferences), NO tenancy data (roles, memberships), and NO billing data.
  * **Immutability:** History arrays are append-only.

-----

## 2\. Data Structure

The dataset is an array of `UserAccount` objects. Below is the canonical JSON structure.

```json
{
  "id": "5f47a3b1d91a6c2588d4e9f1",
  "userName": "SuperUser001",
  "userNameHistory": [
    { "userName": "Admin001", "archivedAt": "2025-01-02T00:00:00Z" }
  ],
  "email": "superuser@holistic.clinic",
  "emailHistory": [
    { "email": "old@example.com", "type": "primary", "archivedAt": "2025-01-01T00:00:00Z" }
  ],
  "phoneNumber": "+447700900000",
  "phoneNumberHistory": [],
  
  "recoveryEmail": "recovery@gmail.com",
  "recoveryPhoneNumber": "+447700900001",
  
  "federatedIdentities": [
    {
      "provider": "google",
      "providerId": "100000000000000000000",
      "email": "superuser@holistic.clinic",
      "linkedAt": "2025-01-01T00:00:00Z"
    }
  ],
  
  "passwordHash": "argon2id$v=19$m=65536,t=3,p=4$salt$hash_placeholder",
  "passwordHistory": [
    { "passwordHash": "old_hash...", "archivedAt": "2025-01-01T00:00:00Z" }
  ],
  
  "mfa": {
    "totp": { "enabled": true, "issuer": "Holistic Clinic", "digits": 6, "enrolledAt": "..." },
    "backupCodes": { "enabled": true, "remainingCodes": 8, "generatedAt": "..." },
    "pushNotification": { "enabled": false, "provider": null, "enrolledAt": null },
    "otp": {
      "email": { "enabled": false, "address": null, "isVerified": false, "enrolledAt": null },
      "sms": { "enabled": false, "phoneNumber": null, "isVerified": false, "enrolledAt": null }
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

-----

## 3\. Interfaces & Implementation

To interact with this data in the `FileSystemUserRepository`, the following TypeScript interfaces are required.

### Core Identity Interface

```typescript
export interface IUserAccount {
  id: string;
  userName: string;
  userNameHistory: IHistoryRecord<string>[];
  
  email: string;
  emailHistory: IContactHistoryRecord[];
  
  phoneNumber: string | null; // E.164 format
  phoneNumberHistory: IContactHistoryRecord[];
  
  recoveryEmail: string | null;
  recoveryPhoneNumber: string | null;
  
  federatedIdentities: IFederatedIdentity[];
  
  passwordHash: string;
  passwordHistory: IHistoryRecord<string>[];
  
  mfa: IMfaConfiguration;
  security: ISecurityContext;
  
  status: 'active' | 'suspended' | 'pending' | 'locked';
  createdAt: string; // ISO 8601
  lastModifiedAt: string; // ISO 8601
}
```

### Sub-Interfaces

```typescript
export interface IHistoryRecord<T> {
  value: T; // e.g., the old username or hash
  archivedAt: string;
}

export interface IContactHistoryRecord {
  value: string;
  type: 'primary' | 'recovery';
  archivedAt: string;
}

export interface IFederatedIdentity {
  provider: 'google' | 'github' | 'microsoft' | 'linkedin' | 'facebook';
  providerId: string; // The external subject ID
  email: string; // The email used at that provider
  linkedAt: string;
}

export interface ISecurityContext {
  isVerified: boolean; // Email/Phone ownership proved
  failedLoginAttempts: number;
  lockoutExpiresAt: string | null;
  termsAcceptedAt: string | null; // Legal audit trail
  lastLoginAt: string | null;
  lastPasswordChangeAt: string | null;
}
```

### MFA Configuration Interface

```typescript
export interface IMfaConfiguration {
  totp: {
    enabled: boolean;
    issuer: string | null;
    digits: number;
    enrolledAt: string | null;
  };
  backupCodes: {
    enabled: boolean;
    remainingCodes: number;
    generatedAt: string | null;
  };
  pushNotification: IGenericMfaMethod;
  otp: {
    email: IOtpMethod;
    sms: IOtpMethod;
  };
  securityKey: {
    enabled: boolean;
    keyNames: string[];
    enrolledAt: string | null;
  };
  biometrics: {
    face: IGenericMfaMethod;
    finger: IGenericMfaMethod;
    iris: IGenericMfaMethod;
  };
  phoneCall: IOtpMethod;
}

interface IGenericMfaMethod {
  enabled: boolean;
  provider: string | null; // e.g., "Apple FaceID", "Firebase"
  enrolledAt: string | null;
}

interface IOtpMethod extends IGenericMfaMethod {
  address?: string | null; // Email or Phone Number
  isVerified: boolean;
}
```

-----

## 4\. System Usage & Logic

### Read Path (Authentication)

1.  **Login Request:** User submits `email` + `password`.
2.  **Lookup:** Repository searches `userAccounts.json` for matching `email`.
3.  **Hash Verification:**
      * **Prod:** Verifies input against `passwordHash` using Argon2id.
      * **Dev:** If hash contains `_placeholder`, performs simple string check (`input === "password"`).
4.  **Security Check:** Checks `security.lockoutExpiresAt`. If present and in future, throws `AccountLockedException`.
5.  **MFA Challenge:** If `mfa.totp.enabled` is true, Service challenges for 6-digit code.

### Write Path (Account Management)

1.  **Registration:**
      * Checks `userName` uniqueness against **Active** users AND `userNameHistory`.
      * Initializes `security` object with defaults (`failedLoginAttempts: 0`).
2.  **Profile Update (Email Change):**
      * Current `email` is pushed to `emailHistory` with `type: 'primary'`.
      * `security.isVerified` is reset to `false` until new email is confirmed.
3.  **Security Events:**
      * **Wrong Password:** Increments `security.failedLoginAttempts`.
      * **Success:** Resets `failedLoginAttempts` to 0; updates `lastLoginAt`.

-----

## 5\. Standards Compliance & Justification

This data model is engineered to meet specific requirements from global standards bodies.

| Standard | Requirement | Implementation in `userAccounts` |
| :--- | :--- | :--- |
| **NIST SP 800-63B** | **Authenticator Lifecycle** | Every MFA method (TOTP, Biometric, Key) has an `enrolledAt` timestamp to track when it was added. |
| **NIST SP 800-63B** | **Throttling** | `failedLoginAttempts` and `lockoutExpiresAt` enable Rate Limiting to prevent online guessing attacks. |
| **NIST SP 800-63B** | **Re-use Prevention** | `passwordHistory` prevents users from cycling previously compromised passwords. |
| **OWASP ASVS 4.0** | **Credential Storage** | `passwordHash` strictly specifies `argon2id`, adhering to V2.4.1 (Password Storage). |
| **OWASP ASVS 4.0** | **Identity Binder** | `recoveryEmail` and `recoveryPhoneNumber` are distinct from primary contacts, allowing secure account recovery. |
| **GDPR / ISO 27001** | **Audit & Consent** | `termsAcceptedAt` proves legal consent. `History` arrays provide an immutable audit trail of identity changes. |
| **FIDO2 / WebAuthn** | **Hardware Keys** | The `securityKey` object supports modern passwordless flows (YubiKey, Passkeys). |

-----

## 6\. Security Considerations for Developers

1.  **No Plaintext:** Never store passwords in plaintext. Use the mock verifier in dev, real Argon2 in prod.
2.  **Idempotency:** When checking for existing users, you **MUST** check `email`, `userName`, and `phoneNumber` to prevent collision attacks.
3.  **Privileged Access:** Only the `AuthService` should have write access to this repository. The `ProfileService` should **READ ONLY** via ID reference.
