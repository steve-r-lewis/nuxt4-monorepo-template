# Polyglot Data Architecture Reference

**Version:** 2.0.0
**Status:** Production-Ready Schema (Mock Implementation)
**Architecture Style:** Microservices / Polyglot Persistence / CQRS

## 1. Executive Summary

The platform uses a **Polyglot Persistence** strategy. Instead of forcing all data into a single database, we use specific technologies best suited for the data type. This ensures scalability, ACID compliance where needed, and schema flexibility where required.

### The Storage Topology

| Container | Technology | Purpose | Data Category | Compliance Focus |
| :--- | :--- | :--- | :--- | :--- |
| **PostgreSQL** | Relational SQL | **Transactional Truth** | Identity, Tenancy, Billing, IAM | ACID, Integrity |
| **CouchDB** | Document NoSQL | **Context & Read Models** | Profiles, CMS, Tenant Dashboards | GDPR, Performance |
| **Memgraph** | Graph DB | **Relationships** | Social Graph, Deep Permissions | Complex Connections |
| **OpenSearch** | Search Engine | **Observability** | Audit Logs, Product Search | NIST Audit, Analytics |
| **MinIO** | Object Store | **Assets** | Images, Documents, Avatars | Data Sovereignty |
| **Valkey** | In-Memory | **Ephemeral State** | Sessions, Rate Limits | OWASP Throttling |
| **QuestDB** | Time Series | Logging and audit |  |  |

---

## 2. PostgreSQL: The Transactional Core
**Location:** `server-data/postgresql/`

This layer holds data that **cannot be lost** and requires strict referential integrity.

### 2.1 Identity Service (`/identity`)
* **File:** `user_accounts.json`
* **Concept:** The "Vault". Contains Secrets (Hashes, MFA keys), Legal Proof (Age Verification), and Contact History.
* **Developer Interface:**
    * `getUserByEmail(email)`: Returns Auth record.
    * `verifyMfa(userId, code)`: Validates TOTP/Backup codes.
* **Standards:** NIST SP 800-63B (Authenticator Lifecycle), OWASP ASVS (Credential Storage).

### 2.2 Tenancy Service (`/tenancy`)
* **Files:** `tenant_registry.json`, `subscription_plans.json`
* **Concept:** The "Phonebook". Defines the hierarchy of Tenant ownership.
* **Key Patterns:**
    * **UPT (User Private Tenant):** Every user has a root tenant ID matching their User ID.
    * **Billing Context:** Tenants handle billing via the `provisioning` object (Self-Pay vs Inherited).
* **Developer Interface:**
    * `getTenantHierarchy(tenantId)`: Returns Parent/Child tree.

### 2.3 IAM Service (`/iam`)
* **Files:** `permissions.json`, `roles.json`
* **Concept:** Hybrid RBAC/ABAC.
* **Structure:**
    * **Permissions:** Static list of `resource:verb` (e.g., `tenant:delete`).
    * **Roles:** Hierarchical definitions using `inherits` (e.g., `Owner` inherits `Admin`).
* **Logic:** Code checks `isOwnerRole` flag to enforce ABAC ownership rules dynamically.

---

## 3. CouchDB: The Context & CMS Layer
**Location:** `server-data/couchdb/`

This layer holds flexible, read-heavy data. It powers the UI and adapts to changing user needs without database migrations.

### 3.1 User Profiles (`/user_profiles`)
* **File:** `profiles.json`
* **Concept:** The "Public Persona".
* **Key Features:**
    * **Granular Privacy:** `privacy.sections` controls visibility of specific fields (DOB, Location).
    * **Metrics:** Pre-aggregated counters (`followersCount`) to prevent expensive graph queries on page load.
    * **Separation:** Contains NO Auth data. Safe to cache at the edge.

### 3.2 Tenant Read Layer (`/tenant_aggregates`)
* **Files:** `5f47....json`, `aaaa....json`
* **Pattern:** **CQRS (Command Query Responsibility Segregation)**.
* **Concept:** These are "Pre-joined" views. A single JSON file contains the Tenant Details + Settings + Active Theme + Member List.
* **Developer Interface:**
    * `getTenantDashboard(id)`: Fetches this single file. No SQL joins required.

### 3.3 CMS & Config (`/cms`, `/system_config`)
* **Files:** `themes/*.json`, `navigation.json`, `app_config.json`.
* **Concept:** Stores the "Look and Feel". Themes use CSS Variables and JSON definitions to allow "Shadowing" (Child tenants overriding Parent themes).

---

## 4. Memgraph: The Social Graph
**Location:** `server-data/memgraph/social_graph/`

This layer handles the complex web of connections between users.

### 4.1 Relationships (`relationships.json`)
* **Concept:** An "Edge Store" mapping `sourceUserId` -> `targetUserId`.
* **Edge Types:**
    * `connection`: Bidirectional (Friend/LinkedIn).
    * `follower`: Unidirectional (Twitter).
    * `colleague`: Context-aware (Scoped to a specific Tenant ID).
    * `block`: Safety feature (Prevents interaction).
* **Performance:** Allows "Degrees of Separation" queries (e.g., "Find friends of friends who like Sailing") which are impossible in SQL.

---

## 5. OpenSearch: Observability & Audit
**Location:** `server-data/opensearch/`

This layer provides "Write-Once, Read-Many" storage for logs and search indices.

### 5.1 System Audit (`/log_streams`)
* **File:** `system_audit.json`
* **Concept:** Immutable security ledger.
* **Schema:**
    * `actorId`: Who did it?
    * `action`: What happened? (`auth.login.fail`, `tenant.delete`)
    * `riskLevel`: Low/Medium/Critical (Triggers SIEM alerts).
    * `context`: User Agent, IP, metadata.
* **Standards:** ISO 27001 (Audit Logging), UK Online Safety Bill (Safety Evidence).

---

## 6. MinIO: Object Storage
**Location:** `backend-mock-storage/minio/`

* **Concept:** S3-Compatible storage for binary assets.
* **Buckets:**
    * `user-avatars`: Publicly readable profile images.
    * `tenant-assets`: Logos, banners, invoice PDFs.
* **Security:** Access is controlled via Presigned URLs generated by the API.

---

## 7. Valkey: The Speed Layer
**Location:** `server-data/valkey/`

* **Concept:** Volatile, high-speed Key-Value store.
* **Use Cases:**
    * **Sessions:** Storing active JWT Refresh Tokens (allow list/deny list).
    * **Rate Limits:** Counters for API throttling (e.g., "User X has made 99/100 requests").
    * **Magic Links:** Temporary tokens for password resets.

---

## 8. Standards & Compliance Matrix

This architecture is explicitly designed to satisfy the following regulatory frameworks.

| Standard | Feature | Implementation |
| :--- | :--- | :--- |
| **GDPR (EU)** | **Right to be Forgotten** | Relationship edges and Profile docs can be hard-deleted without breaking Transactional (SQL) integrity. |
| **GDPR (EU)** | **Data Portability** | The `userAccounts.compliance.gdpr` object tracks export requests. |
| **NIST SP 800-63B** | **Authenticator Lifecycle** | `userAccounts.mfa` tracks enrollment dates and provider details for every factor. |
| **UK Online Safety Bill** | **Age Assurance** | `userAccounts.compliance.ageVerification` separates "Legal Age" (Verified) from "Social Age" (Profile). |
| **OWASP ASVS** | **Access Control** | Hybrid RBAC/ABAC ensures users can only access data they own or are assigned to. |
| **PCI-DSS** | **Billing Isolation** | No credit card data is stored locally. `subscription_plans.json` only holds Tier definitions; Stripe holds the PAN. |

---

## 9. Developer Workflow (How to use this)

### Reading Data
1.  **Profile Page:** Frontend requests `GET /api/profile/:id`.
    * Backend checks **Valkey** for Cache.
    * If miss, fetches **CouchDB** `profiles.json`.
2.  **Dashboard:** Frontend requests `GET /api/tenant/:id`.
    * Backend fetches **CouchDB** `tenant_aggregates/{id}.json`.
    * (Optional) Backend queries **Memgraph** for "Online Colleagues".

### Writing Data
1.  **Update Bio:** `POST /api/profile`.
    * Updates **CouchDB**.
    * Logs event to **OpenSearch**.
2.  **Change Password:** `POST /api/auth/password`.
    * Updates **PostgreSQL** (Accounts).
    * Revokes sessions in **Valkey**.
    * Logs "Critical" event to **OpenSearch**.
    * Sends Email via Notification Service.

### Creating a Tenant
1.  **Request:** `POST /api/tenant`.
2.  **Transaction:**
    * Create Record in **PostgreSQL** (`tenant_registry`).
    * Create Aggregate File in **CouchDB** (`tenant_aggregates`).
    * Assign `role_tenant_owner` in **PostgreSQL** (IAM).
    * Update `provisioning` quotas in **PostgreSQL**.

---

## 10\. Simulated Polyglot Persistence Layer

### 10.1 Overview

To support the Microservices architecture defined in our System Specification, the backend does not rely on a single monolithic database. Instead, it employs a **Polyglot Persistence** strategy, utilizing specific database technologies best suited for different types of data.

In our development environment, we simulate this infrastructure using a structured file-system mock. While these are physically JSON files on a disk, the application architecture treats them as distinct network-isolated database containers.

### 10.2 Directory Structure & Technology Mapping

The `server-data` directory is organized to mirror the intended production infrastructure containers.

| Application | Technology | Description | Technology |
| :--- | :--- | :--- | :--- |
| CouchDB | **Dynamic Data:** | Product attributes, flexible User Profiles, CMS pages. | Document Store (NoSQL) **Schema-less flexibility.** |
| PostgreSQL | **Transactional Data:** | User Accounts, Ledgers, Invoices, Orders. | Relational SQL (ACID) **Strict ACID compliance.** |
| OpenSearch | **Indexing:** | Full-text search for Products/Users. | Also stores Logs. |
| FluentBit | **Flow:** | Container Logs → Fluent Bit → OpenSearch. | Search Engine & Log Aggregation |
| Memgraph | **Deep Relationships:** | Fraud detection, social connections, recommendation engines, and permission inheritance. | Graph Database **In-memory & Streaming.** |
| Valkey | **Speed:** | Caching user sessions, frequent SQL queries, and API responses. | In-Memory Key-Value Store. |

```text
~/server-data/
├── couchdb                                   # FLEXIBLE DOCUMENTS
│   ├── cms                                   # Service: Content Management, Theme/Content
│   │   ├── navigation.json
│   │   ├── themes                            # (JSON Theme definitions)
│   │   │   ├── 1b9a6c4e83f027d5a2e8b1c6.json
│   │   │   ├── 7f2d8a1b5e39c064d8f2a4e7.json
│   │   │   ├── a3c8f1e459b8726d4e1c0a5b.json
│   │   │   ├── d45e2b81f396a74c82d0e17f.json
│   │   │   └── dJKnu457dh387dgasdjgysaH.json
│   │   └── themesList.json
│   ├── system-config                         # Service: Control Plane
│   │   └── appConfig.json
│   ├── tenant-aggregates                     # Service: Tenant Read Layer
│   │   ├── 044dedcfffefa5956a0c5226.json
│   │   ├── 100000000000000000000000.json
│   │   ├── 5f47a3b1d91a6c2588d4e9f1.json
│   │   ├── 8a1b2c3d4e5f678901234567.json
│   │   ├── 9876543210fedcba98765432.json
│   │   ├── aaaaaaaaaaaaaaaaaaaaaaaa.json
│   │   ├── bbbbbbbbbbbbbbbbbbbbbbbb.json
│   │   ├── c0d1e2f3a4b5c6d7e8f9a0b1.json
│   │   └── c93bc49a26766d9b59bc2e65.json
│   └── user-profiles                         # Service: User Profile
│       └── userProfiles.json                 # (Bio, Preferences, Avatar Links - Evolving Schema)
├── memgraph                                  # GRAPH & RELATIONSHIPS
│   └── social-graph                          # Service: Social Network
│       └── relationships.json                # (Nodes & Edges: Friends, Blocks, Follows)
├── minio                                     # BLOB STORAGE
│   └── buckets
│       ├── tenant-assets
│       ├── user-avatars
│       └── user-header-backgrounds
│           ├── autumn-dark.png
│           ├── autumn-light.png
│           ├── default-dark.png
│           ├── default-light.png
│           ├── spring-dark.png
│           ├── spring-light.png
│           ├── summer-dark.png
│           ├── summer-light.png
│           ├── winter-dark.png
│           └── winter-light.png
├── opensearch                                # SEARCH & LOGS
│   ├── log-streams                           # Service: Observability (FluentBit Destination)
│   │   └── systemAudit.json                  # (Append-only logs)
│   └── search-indices                        # Service: Catalog/Search
│       └── .keep
├── postgresql                                # ACID TRANSACTIONS
│   ├── iam                                   # Service: Authorization (RBAC)
│   │   ├── platformPermissions.json          # (Static Definitions)
│   │   └── platformPolicies.json             # (Role Definitions)
│   ├── identity                              # Service: Authentication
│   │   └── userAccounts.json                 # (Credentials, MFA, Salt - Rigid Schema)
│   └── tenancy                               # Service: Tenant Manager
│       ├── tenantRegistry.json               # (The "Phonebook" - Strict Relational)
│       └── subscriptionPlans.json            # (Billing Tiers)
└── valkey                                    # CACHE
    ├── rate-limits                           # (Active JWTs)
    └── sessions                              # (API Counters)
```

### 10.3 Technology Justification

We use specific stores for specific data types to ensure compliance, performance, and scalability.

#### 10.3.1 PostgreSQL (Transactional Data)

  * **Purpose:** The "Source of Truth" for critical business data.
  * **Why:** We require strict **ACID compliance** (Atomicity, Consistency, Isolation, Durability) for identity, billing, and permissions. Relational constraints ensure that a Tenant cannot exist without an Owner, and an Invoice cannot exist without a Tenant.
  * **Contents:** User Accounts, Password Hashes, Tenant Registry, Billing Plans, RBAC Roles.

#### 10.3.2 CouchDB (Dynamic Data)

  * **Purpose:** Handling flexible, evolving data structures.
  * **Why:** User Profiles and CMS Themes often require schema changes (e.g., adding a "Hobbies" section or a new CSS variable). A Document Store allows us to store arbitrary JSON structures without complex database migrations. It also supports high-concurrency reads for the frontend.
  * **Contents:** User Profiles, Theme Definitions, Navigation Trees, Aggregated Dashboard Data.

#### 10.3.3 Memgraph (Deep Relationships)

  * **Purpose:** Mapping the connections between entities.
  * **Why:** In a SQL database, finding "Friends of Friends" requires expensive recursive joins ($O(n^2)$ or worse). In a Graph database, this is a native traversal operation ($O(1)$). This powers our permission inheritance and social networking features.
  * **Contents:** The Social Graph (Nodes and Edges), Friendships, Blocks, Follows.

#### 10.3.4 OpenSearch (Indexing & Observability)

  * **Purpose:** "Write-Once, Read-Many" storage for analysis.
  * **Why:**
    1.  **Logging:** We stream logs via **FluentBit** to OpenSearch to create an immutable audit trail required for ISO/NIST compliance.
    2.  **Search:** It provides "Fuzzy Matching" and inverted indices for product catalogs, allowing users to search for "blue shoes" and find relevant results instantly.
  * **Contents:** System Audit Logs, Product Search Indices.

#### 10.3.5 Valkey (Speed & Caching)

  * **Purpose:** Storing ephemeral, high-velocity data.
  * **Why:** Disk I/O is too slow for checking session validity on every API call. We use an in-memory store to handle millions of checks per second. If this data is lost (server restart), the user simply logs in again; no persistent data is lost.
  * **Contents:** Active JWT Sessions, OTP codes, API Rate Limit counters.

#### 10.3.6 MinIO (Object Storage)

  * **Location:** `~/backend-mock-storage/minio/`
  * **Purpose:** Storing binary blobs (Files).
  * **Why:** Storing images inside a database is an anti-pattern that bloats backups and kills performance. MinIO simulates an S3-compatible object storage server.
  * **Contents:** User Avatars, Tenant Logos, Invoice PDFs.

### 10.4 Developer Guidelines

When working with the repositories:

1.  **Respect the Boundaries:** Do not create foreign keys between distinct stores (e.g., do not try to link a PostgreSQL table directly to a CouchDB document). Use the `id` string as a soft reference.
2.  **Repository Isolation:** The `FileSystemUserRepository` should only touch the `postgresql/identity` folder. It should *not* read from `couchdb/user-profiles`. If you need profile data, you must inject the `ProfileRepository`.
3.  **Simulate Latency:** Remember that in production, fetching data from Memgraph and then PostgreSQL involves two network calls. Do not assume instant data consistency between these folders.

---

## 11. Mock Data Registry Reference

**Version:** 2.0.0
**Location:** `~/server-data/`
**Architecture:** Simulated Polyglot Persistence (Microservices)

### 11.1. Overview

This directory is not merely a collection of JSON files; it is a structural simulation of a production-grade **Microservices Data Layer**.

In a production environment, these directories represent distinct, network-isolated database clusters (PostgreSQL, CouchDB, Redis, etc.). The application code treats them as separate connections to enforce architectural discipline (e.g., you cannot perform a SQL `JOIN` between a file in `postgresql/` and a file in `couchdb/`).

### 11.2. Directory & File Reference

#### 11.2.1 🐘 PostgreSQL (Transactional Data)
**Path:** `server-data/postgresql/`
**Technology:** Relational SQL (ACID Compliant)
**Purpose:** The "Source of Truth" for critical business data requiring strict integrity and atomic transactions.

| Directory / File | Service Owner | Description |
| :--- | :--- | :--- |
| **`identity/`** | **Auth Service** | **The Identity Vault.** |
| ├── `userAccounts.json` | Authentication | Stores credentials (hashes), salts, MFA secrets, and legal compliance proofs (Age Verification). **Never exposed to the frontend.** |
| **`tenancy/`** | **Tenant Service** | **The Corporate Registry.** |
| ├── `tenantRegistry.json` | Tenant Manager | The hierarchical "Phonebook" of all tenants. Defines Parent/Child relationships and Ownership. |
| ├── `subscriptionPlans.json` | Billing | Definitions of pricing tiers (Free, Pro, Enterprise) and their associated hard limits (quotas). |
| **`iam/`** | **IAM Service** | **Access Control.** |
| ├── `platformPermissions.json` | Authorization | A static registry of all available system actions (`resource:verb`), grouped by domain. |
| ├── `platformPolicies.json` | Authorization | Definitions of **Roles** (e.g., "Tenant Owner") and their permission sets, including inheritance rules. |

---

#### 11.2.2 🛋️ CouchDB (Dynamic Documents)
**Path:** `server-data/couchdb/`
**Technology:** Document Store (NoSQL)
**Purpose:** Handling flexible, schema-less data that evolves frequently (UI configurations, user bios) and requires high-speed read access.

| Directory / File | Service Owner | Description |
| :--- | :--- | :--- |
| **`user-profiles/`** | **Profile Service** | **The Social Persona.** |
| ├── `userProfiles.json` | User Profile | Stores public/private profile details, preferences, and pre-calculated metrics. distinct from `userAccounts`. |
| **`tenant-aggregates/`** | **Dashboard Service** | **The Read Model (CQRS).** |
| ├── `[uuid].json` | Tenant Manager | Pre-assembled JSON blobs containing everything needed to render a Tenant Dashboard (Settings + Theme + Members) in one fetch. |
| **`cms/`** | **CMS Service** | **Content Management.** |
| ├── `navigation.json` | Layout Manager | Defines the global and contextual navigation menu structures. |
| ├── `themesList.json` | Theme Manager | Metadata list of available visual themes. |
| └── `themes/*.json` | Theme Manager | Detailed CSS variable definitions for specific themes (Winter, Autumn, etc.). |
| **`system-config/`** | **Control Plane** | **Global Settings.** |
| └── `appConfig.json` | System | Global flags, feature toggles, and environment variables exposed to the app. |

---

#### 11.2.3 🕸️ Memgraph (Social Graph)
**Path:** `server-data/memgraph/`
**Technology:** Graph Database (Cypher Query Language)
**Purpose:** managing deep relationships and traversals that are inefficient in SQL.

| Directory / File | Service Owner | Description |
| :--- | :--- | :--- |
| **`social-graph/`** | **Social Service** | **The Network Edge Store.** |
| └── `relationships.json` | Social Network | Maps connections between entities (`source` -> `target`). Handles Friends, Followers, Blocks, and hierarchical colleagues. |

---

#### 11.2.4 🔍 OpenSearch (Observability & Search)
**Path:** `server-data/opensearch/`
**Technology:** Search Engine (Inverted Index)
**Purpose:** "Write-Once, Read-Many" storage for logs and full-text search capabilities.

| Directory / File | Service Owner | Description |
| :--- | :--- | :--- |
| **`log-streams/`** | **Audit Service** | **Immutable Audit Trail.** |
| └── `systemAudit.json` | Security | A chronological log of security events (Logins, Updates, Deletions) tagged with Risk Levels. |
| **`search-indices/`** | **Search Service** | **Product/Content Catalog.** |
| └── `.keep` | Catalog | (Placeholder) Will store optimized indices for searching products across multiple tenants. |

---

#### 11.2.5 ⚡ Valkey (Cache & Speed)
**Path:** `server-data/valkey/`
**Technology:** In-Memory Key-Value Store (Redis-compatible)
**Purpose:** Storing ephemeral data that expires or changes rapidly.

| Directory / File | Service Owner | Description |
| :--- | :--- | :--- |
| **`sessions/`** | **Auth Service** | **Active Sessions.** |
| └── `.keep` | Authentication | (Mock) Where active JWT Refresh Tokens would be stored to allow for instant revocation. |
| **`rate-limits/`** | **Gateway** | **API Throttling.** |
| └── `.keep` | Security | (Mock) Counters to track API usage per IP/User to prevent abuse. |

---

#### 11.2.6 🗄️ MinIO (Object Storage)
**Path:** `backend-mock-storage/minio/`
**Technology:** S3-Compatible Blob Storage
**Purpose:** Storing binary files (images, PDFs) outside of the database to maintain performance.

| Directory | Content Type | Description |
| :--- | :--- | :--- |
| **`buckets/user-avatars/`** | Images | Profile pictures uploaded by users. Publicly readable. |
| **`buckets/tenant-assets/`** | Images/Docs | Corporate logos, banner images, and generated invoices. |
| **`buckets/user-header-.../`** | Images | Standard background options for profile headers. |

---

### 11.3. Data Flow Examples

#### Scenario A: User Login
1.  **Auth Service** reads `postgresql/identity/userAccounts.json` to verify Hash and MFA.
2.  **Auth Service** writes a new Session token to `valkey/sessions/`.
3.  **Audit Service** appends a "Login Success" event to `opensearch/log-streams/systemAudit.json`.

#### Scenario B: Rendering the Dashboard
1.  **Dashboard Service** reads `couchdb/tenant-aggregates/[id].json` for the main view.
2.  **Profile Service** reads `couchdb/user-profiles/userProfiles.json` to show the current user's avatar in the corner.
3.  **Social Service** queries `memgraph/social-graph/relationships.json` to show "Online Colleagues" in the sidebar.

#### Scenario C: Creating a Sub-Tenant (Shop)
1.  **Tenant Service** checks `postgresql/tenancy/subscriptionPlans.json` to ensure the parent company has quota.
2.  **Tenant Service** writes new record to `postgresql/tenancy/tenantRegistry.json`.
3.  **IAM Service** updates `postgresql/iam/` to assign the creator as "Owner".
4.  **Dashboard Service** generates a new aggregate file in `couchdb/tenant-aggregates/`.
