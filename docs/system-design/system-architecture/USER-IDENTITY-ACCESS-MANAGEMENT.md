# Specification: User Identity & Access Management (IAM)

## 1. Introduction & Philosophy

This IAM specification enforces a **User-Centric Architecture**. Unlike traditional systems where users are subordinate to tenants, this system treats the **User (Sovereign Identity)** as the root entity.

* **Identity Sovereignty:** The User exists independently of any Tenant.
* **Contextual Access:** Authorization is derived from the intersection of **Who** (Identity), **Where** (Tenant Context), and **What** (Resource Attributes).
* **Separation of Concerns:**
    * **Authentication (AuthN):** Handled globally by the Platform.
    * **Authorization (AuthZ):** Handled contextually via Hybrid RBAC/ABAC.

---

## 2. Identity Management (The User Entity)

The User Entity is split into two distinct data structures to separate **Security/Compliance** from **Social/Display** concerns.

### 2.1 The User Account (Security & Compliance)
**Source:** `userAccounts.json`

This entity handles authentication, recovery, and legal compliance. It is never exposed publicly.

#### 2.1.1 Core Identifiers
* **`id` (UUID):** The immutable primary key.
* **`userName`:** Unique system handle (e.g., "SteveLewis"). History is tracked in `userNameHistory` to prevent impersonation after renames.
* **`email`:** Multi-faceted field supporting `primary` and `recovery` types. History is tracked in `emailHistory`.

#### 2.1.2 Authentication Methods
* **Password:** Stored using Argon2id hashing (`argon2id$v=19...`). History is retained to prevent reuse.
* **Federated Identity:** Supports OIDC providers (Google, GitHub, LinkedIn). Stores `provider`, `providerId`, and `linkedAt` timestamp.

#### 2.1.3 Multi-Factor Authentication (MFA) Strategy
The system supports a tiered MFA model stored in the `mfa` object:
1.  **TOTP (Time-Based OTP):** Standard app-based codes (Google Authenticator/Authy).
2.  **Backup Codes:** Static hashed codes for emergency recovery.
3.  **Hardware Keys (FIDO2/WebAuthn):** YubiKeys, stored in `securityKey`.
4.  **Channel OTP:** Email (Verified) or SMS (Low security).

#### 2.1.4 Compliance & Verification (KYC)
To support different Tenant types (e.g., Financial vs. Social), the User entity includes a `compliance` object:
* **Age Verification:** Tracks `status`, `method` (e.g., `credit_card`, `open_banking`), and `assuranceLevel`.
* **KYC (Know Your Customer):** Tracks identity verification status (`verified`, `unverified`) and review timestamps.
* **GDPR/Privacy:** Logs `consentVersion` and data export/deletion requests.

---

### 2.2 The User Profile (Display & Preferences)
**Source:** `userProfiles.json`

This entity handles the user's public persona, preferences, and platform interaction data.

#### 2.2.1 Profile Data Structure
* **Identity Projection:** `displayName`, `slug`, `avatar` (icon), and `profilePhotoURL`.
* **Rich Metadata:** `bio`, `socialLinks`, and structured `details` (Location, Education, Work History).
* **Reputation Metrics:** `profileScore`, `followersCount`, and `reputationScore` to support community tenant types.

#### 2.2.2 Privacy & Visibility Controls
The system implements granular privacy controls defined in the `privacy` object:
* **Global Visibility:** `public`, `private`, or `connections`.
* **Sectional Visibility:** Specific overrides for `bio`, `location`, `professional` data.
* **Cookie Consents:** Granular tracking of `necessary`, `functional`, and `marketing` consents.

#### 2.2.3 Platform Preferences
Stored in the `preferences` object to ensure consistent UX across devices:
* `themeMode` (Light/Dark/System).
* `locale` (e.g., `en-GB`).
* `lastActiveTenantId`: Ensures the user lands in their last visited context upon login.

---

## 3. Access Management (Authorization)

The system utilizes a **Hybrid RBAC/ABAC Model**.

### 3.1 Role-Based Access Control (RBAC)
**Source:** `roles.json`

Roles are assigned at the **Tenant Level**. They utilize an inheritance model to reduce duplication.

#### 3.1.1 Role Hierarchy
The roles enforce a strict inheritance tree:

1.  **`role_system_owner`** (Root):
    * *Permissions:* `["*"]` (Wildcard Access).
    * *Scope:* Platform-wide.
2.  **`role_tenant_owner`**:
    * *Inherits:* `role_tenant_admin`.
    * *Adds:* `tenant:delete`, `billing:manage`, `tenant:transfer`.
3.  **`role_tenant_admin`**:
    * *Inherits:* `role_member_manager`, `role_editor`.
    * *Adds:* `tenant:update`, `theme:create`.
4.  **`role_member_manager`**:
    * *Inherits:* `role_viewer`.
    * *Adds:* `member:invite`, `member:remove`.
5.  **`role_editor`**:
    * *Inherits:* `role_viewer`.
    * *Adds:* `content:create`, `content:publish`.
6.  **`role_viewer`**:
    * *Base Role:* Read-only access (`content:read`, `tenant:read`).

### 3.2 Permission Registry (Atomic Actions)
**Source:** `permissions.json`

Permissions are grouped by **Domain** and assigned a **Risk Level**.

| Domain | Key Permissions | Risk Level |
| :--- | :--- | :--- |
| **Tenancy** | `tenant:create`, `tenant:transfer`, `tenant:delete` | Critical |
| **Billing** | `billing:view`, `billing:manage` | Critical |
| **Membership** | `member:invite`, `member:update_role` | High |
| **Content** | `content:create`, `content:publish`, `content:delete` | Medium/High |
| **Themes** | `theme:update`, `theme:publish`, `theme:share` | Medium/Critical |
| **Logs** | `system:audit_log`, `tenant:usage_log` | Medium |

### 3.3 Attribute-Based Access Control (ABAC)
**Source:** `identityTenancyAndResources.md`

While RBAC grants broad access (e.g., "Can edit content"), ABAC restricts specific actions based on attributes.

**Evaluation Logic:**
1.  **Subject:** User Attributes (`id`, `compliance.ageVerification.minAgeMet`).
2.  **Resource:** Asset Attributes (`ownerId`, `status`, `sensitivity`).
3.  **Context:** Environment (`tenant.type`, `currentTime`).

**Standard Policies:**
* **The Author Policy:** Users can `content:update` IF `resource.created_by == user.id`.
* **The Draft Policy:** Users can `content:delete` IF `resource.status == 'DRAFT'`.
* **The Compliance Policy:** Users can `content:view_sensitive` IF `user.compliance.kyc.status == 'verified'`.

---

## 4. Tenancy Architecture

**Source:** `tenantRegistry.json` & `identityTenancyAndResources.md`

### 4.1 Tenant Typology & Registration
The `tenantRegistry` defines two primary categories of tenants:

#### 4.1.1 Personal Scope (UPT)
* **Type:** `personal`
* **Naming Convention:** `[UserName] Personal Scope` (e.g., "Steve Lewis Personal Scope").
* **Slug:** Derived from User Name (e.g., `steve-lewis-personal`).
* **Owner:** The specific User ID.
* **Parent:** `null` (UPTs are root nodes for the user).

#### 4.1.2 Shared Scope (Contextual)
* **Types:** `company`, `organisation`, `shop`.
* **Hierarchy:** Supports nesting via `parentId`.
    * *Example:* "Acme Corp Shop" (`parentId: "beta-inc"`).
* **Owner:** A specific User ID (The Tenant Creator/Owner).

### 4.2 Subscription Plans & Quotas
**Source:** `subscriptionPlans.json`

Access to tenant features is gated by the Subscription Tier linked to the Tenant.

| Plan | Target | Key Quotas | Key Features |
| :--- | :--- | :--- | :--- |
| **Community Free** | Individuals | 1 Tenant, 1GB Storage | Basic Access |
| **Developer Pro** | Builders | 5 Tenants, API Access | Webhooks, Theme Editor |
| **Business Pro** | Companies | 100 Members, Analytics | Priority Support, No Branding |
| **Enterprise** | Large Scale | Unlimited | SSO Enforced, White Labeling |

---

## 5. Implementation Roadmap

Based on the datasets provided, the following development phases are recommended:

### Phase 1: Identity Core
1.  Implement `UserAccount` schema with Argon2id hashing and MFA scaffolding.
2.  Build the "Registration Vector" that auto-provisions a `personal` Tenant (UPT) in the `TenantRegistry`.
3.  Implement the `UserProfile` endpoints for managing preferences and avatars.

### Phase 2: Authorization Engine
1.  Load `roles.json` and `permissions.json` into a persistent store (Redis/Database).
2.  Implement the **Nuxt Middleware** to intercept requests:
    * Resolve `tenant_id` from URL/Header.
    * Load User's `role` for that specific Tenant.
    * Verify `permissions` against the requested route/action.

### Phase 3: The Context Switcher
1.  Build the "Lobby" UI using `tenantRegistry.json` to list all tenants where `ownerId == user.id` OR `member_list` contains `user.id`.
2.  Implement the "Session Context" in Pinia/State to hold the `currentTenant` and `currentUserRole`.












----

Here is the **User Identity and Access Management (IAM) Specification**, refined to align with your Event-Driven Microservices architecture and the correct User/UPT canonical relationship.

----

# System Specification: User Identity & Access Management (IAM)

## 1. Architectural Principles

This IAM specification enforces a **User-Centric Multi-Tenant Architecture**. The fundamental atomic unit of the platform is the **User-in-Context**.

### 1.1 The Canonical Context (Identity Sovereignty)
Contrary to traditional models where a user is "floating" until assigned to a company, this architecture asserts that **User Identity cannot exist without Context**.
* **The UPT Axiom:** Every `User` entity is inextricably paired 1:1 with a **User Private Tenant (UPT)** upon creation.
* **Sovereignty Definition:** "Identity Sovereignty" refers to the User+UPT pair existing independently of any *external* or *shared* Tenant (e.g., a Company or Club). The User carries their UPT (their "Home") with them as they traverse other contexts.

### 1.2 Microservices Boundaries
To support an event-driven architecture, IAM responsibilities are decoupled across three primary domains:
1.  **Identity Service (AuthN):** Manages Credentials, MFA, Compliance (KYC), and Session tokens. It is the "Gatekeeper".
2.  **Profile Service:** Manages public persona, preferences, and rich metadata. It is the "Directory".
3.  **Policy Service (AuthZ):** Manages Roles, Permissions, and the hybrid RBAC/ABAC evaluation engine.

---

## 2. Domain Entities & Data Schema

### 2.1 The Identity Aggregate (Secure)
**Service Owner:** `Identity Service`
**Source Reference:** `userAccounts`

This aggregate handles high-security authentication data. It is never exposed to frontend clients directly.

#### 2.1.1 Schema Definition
* **Primary Key:** `id` (UUIDv4) - Immutable.
* **Canonical Identifiers:**
    * `userName` (Unique, Mutable): System handle (e.g., "KarlMarx"). History must be tracked to prevent ID-squatting or impersonation via rename.
    * `email` (Unique): Supports multiple entries typed as `primary` or `recovery`.
* **Credential Store:**
    * `passwordHash`: Argon2id algorithm (`argon2id$v=19...`) with mandatory salt and work factors.
    * `federatedIdentities`: Array of OIDC links (Google, GitHub) storing `providerId` and `linkedAt`.
* **Compliance Object:**
    * Stores `kyc.status` and `ageVerification`. This data is critical for gating access to regulated Tenant Types (e.g., Financial Services).

#### 2.1.2 MFA Strategy
The system implements a hierarchical MFA model stored in the `mfa` object:
* **Level 1 (High Assurance):** Hardware Keys (`securityKey` - WebAuthn/FIDO2).
* **Level 2 (Standard):** TOTP (`totp` - Authenticator Apps).
* **Level 3 (Fallback):** Backup Codes (`backupCodes` - Hashed).
* **Level 4 (Low Assurance):** Channel OTP (`otp.email`).

---

### 2.2 The Profile Aggregate (Public)
**Service Owner:** `Profile Service`
**Source Reference:** `userProfiles.json`

This aggregate represents the User's projection into the ecosystem.

#### 2.2.1 Schema Definition
* **Identity Projection:**
    * `slug`: URL-friendly identifier derived from `userName`.
    * `avatar`: Icon/Glyph reference (e.g., `lucide:shield-alert`).
    * `profilePhotoURL`: Public CDN link.
* **Platform Preferences:**
    * `lastActiveTenantId`: Critical for routing the user to their last known context (UPT or Company) upon login.
    * `themeMode`: UX preference (Light/Dark).
* **Reputation Metrics:**
    * `reputationScore` & `profileScore`: Calculated integers derived from platform activity, utilized by "Community" tenant types for trust levels.

#### 2.2.2 Privacy Controls
* **Granularity:** Visibility is controlled at the *section* level (`details.personal`, `details.location`).
* **Scopes:** `public`, `connections` (mutual link), `private`.

---

### 2.3 The Tenancy Aggregate
**Service Owner:** `Tenant Service`
**Source Reference:** `tenantRegistry.json`

#### 2.3.1 The UPT Structure
* **Type:** `personal`.
* **Naming Convention:** `[DisplayName] Personal Scope`.
* **Owner:** Strictly mapped `ownerId == User.id`.
* **Constraint:** A User can own exactly **one** active Tenant of type `personal`.

#### 2.3.2 Contextual Tenant Structure
* **Types:** `company`, `organisation`, `club`, `project`.
* **Hierarchy:** Supports recursive nesting via `parentId` (e.g., "Acme Shop" is a child of "Acme Corp").
* **Subscription:** Links to a `subscriptionPlan` determining quotas (e.g., "Business Pro" allows 10 tenants, 100GB storage).

---

## 3. Access Control Specification (AuthZ)

The platform utilizes a **Context-Aware Hybrid Access Model**.

### 3.1 Role Engineering (RBAC)
**Service Owner:** `Policy Service`
**Source Reference:** `roles.json`

Roles are not global; they are applied **per Tenant context**.

#### 3.1.1 Role Inheritance Model
To minimize redundancy, roles inherit permissions from lower-tier roles:
1.  **`role_system_owner`** (Root): Grants wildcard `*` access.
2.  **`role_tenant_owner`**: Inherits `role_tenant_admin`. Adds destructive capabilities (`tenant:delete`, `tenant:transfer`).
3.  **`role_tenant_admin`**: Inherits `role_editor`. Adds structural management (`tenant:update`, `theme:create`).
4.  **`role_editor`**: Inherits `role_viewer`. Adds content creation (`content:create`, `content:publish`).
5.  **`role_viewer`**: Base read-only access.

### 3.2 Permission Registry
**Source Reference:** `permissions.json`

Permissions are atomic strings namespaced by domain.

* **Critical Risk:** `tenant:delete`, `billing:manage`, `system:root`. These require re-authentication (sudo mode) before execution.
* **High Risk:** `content:publish`, `member:remove`.
* **Low Risk:** `content:read`, `member:list`.

### 3.3 Hybrid Evaluation Logic (The Policy Engine)
When a User requests an action, the Policy Service evaluates the **Intersection** of RBAC and ABAC.

**Formula:**
$$Decision = (RBAC\_Allow \lor Is\_Owner) \land (\neg RBAC\_Deny) \land (ABAC\_Policy)$$

#### 3.3.1 Evaluation Pipeline
1.  **Context Resolution:** Identify the target `TenantID`.
2.  **Role Lookup:** Fetch the User's role *within that Tenant*.
3.  **RBAC Check:** Does the role possess the required permission (e.g., `content:delete`)?
4.  **ABAC Refinement:**
    * *Draft Policy:* If resource is `status:DRAFT` and `resource.created_by == user.id` → **ALLOW**.
    * *Locked Policy:* If resource is `status:PUBLISHED` and User is NOT `role_tenant_admin` → **DENY**.

---

## 4. Event-Driven Workflows

In a microservices architecture, actions emit domain events that trigger side effects across services.

### 4.1 User Registration (The "Big Bang")
When a new user registers, the following event chain ensures the Canonical Context is established.

1.  **Command:** `RegisterUser(email, password)`
2.  **Event:** `Identity.UserCreated`
    * *Payload:* `{ userId: "uuid", email: "..." }`
3.  **Reactor (Tenant Service):** Listens for `UserCreated`.
    * *Action:* Provisions the **UPT**.
    * *Logic:* Creates Tenant of type `personal`, sets `ownerId = userId`.
4.  **Event:** `Tenant.UPTProvisioned`
    * *Payload:* `{ tenantId: "uuid", ownerId: "uuid" }`
5.  **Reactor (Profile Service):** Listens for `UPTProvisioned`.
    * *Action:* Creates the User Profile and sets `upt_tenant_id`.

### 4.2 Contextual Switching
When a user switches from their UPT to a Company Tenant.

1.  **Command:** `SwitchContext(targetTenantId)`
2.  **Validation:**
    * Check `TenantMembers` table: Is `User.id` a member of `targetTenantId`?
    * Check `UserAccount.status`: Is the user active?
3.  **Result:** Issue a new **Session Token** (JWT) containing:
    * `sub`: User ID
    * `tid`: **Target Tenant ID** (The Context)
    * `roles`: `['role_editor']` (Role *inside* that tenant)

### 4.3 Content Publishing (Transfer of Sovereignty)
When a user moves an asset from UPT to a Company.

1.  **Command:** `PublishAsset(assetId, targetTenantId)`
2.  **Validation:**
    * User must own Asset (ABAC).
    * User must have `content:publish` in Target Tenant (RBAC).
3.  **Event:** `Resources.AssetTransferred`
    * *Payload:* `{ assetId, fromTenant: "UPT_ID", toTenant: "COMPANY_ID", originalAuthor: "User_ID" }`
4.  **Side Effect:**
    * Asset `tenant_id` updates to Company ID.
    * Asset `status` updates to `PUBLISHED`.
    * Audit Log created in Target Tenant.