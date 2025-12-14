# System Schema Reference: `appConfig`

**Version:** 1.0.0
**Context:** Control Plane / System Configuration
**Data Source:** `server-data/couchdb/system-config/appConfig.json`
**Storage Engine:** CouchDB (Document Store)

## 1\. Overview

The `appConfig.json` file serves as the **Central Nervous System** for the application's runtime behavior. It stores global feature flags, environment constraints, and system-wide default settings that apply to *all* tenants and users.

**Architectural Purpose:**

  * **Feature Toggling:** Enables/disables features (e.g., "Maintenance Mode", "Beta Registration") without code deployments.
  * **Environment Abstraction:** Allows the same frontend build to behave differently in `staging` vs `production` by reading this config at runtime.
  * **Global Limits:** Defines hard caps for file uploads, rate limits, and session timeouts that override tenant-specific settings.

-----

## 2\. Data Structure

This section of the document serves as the primary developer guide for understanding, configuring, and extending the application’s **federated identity provider configuration system**. It outlines structural conventions, configuration schemas, environment-driven overrides, validation logic, and integration patterns used within the repository.

This repository defines a modular, extensible configuration layer designed to support dozens of identity providers (IdPs) across **OIDC**, **SAML**, and vendor-specific authentication mechanisms.

The dataset is a single `AppConfig` object (or an array of config blocks if segmented by environment).

**Canonical JSON (Proposed Standard):**

```json
{
  "system": {
    "maintenanceMode": false,
    "maintenanceMessage": "We are performing scheduled upgrades.",
    "environment": "production",
    "version": "2.4.0"
  },
  "features": {
    "publicRegistration": true,
    "socialLogin": true,
    "betaFeatures": ["ai_assistant", "dark_mode_v2"]
  },
  "limits": {
    "maxUploadSizeMB": 10,
    "defaultSessionTimeoutMinutes": 60,
    "rateLimitPerMinute": 1000
  },
  "legal": {
    "tosVersion": "2.1",
    "privacyPolicyUrl": "/legal/privacy",
    "termsUrl": "/legal/terms"
  }
}
```

---

### 2.1. Architecture Summary

The application maintains a consolidated identity configuration under the global object:

```
identity.federation.providers[]
```

Each provider entry is self-contained, strongly typed (if using TypeScript), and supports dynamic activation, protocol-specific configuration, attribute mapping, and security policy expectations.

The configuration system is intentionally:

* **Extensible**: new IdPs can be added by appending entries.
* **Protocol-aware**: OIDC and SAML providers follow distinct key conventions.
* **Environment-driven**: secrets and tenant-specific values are injected via environment variables.
* **Validation-enforced**: configuration is checked at runtime or build-time before use.

---

### 2.2. Provider Configuration Structure

A typical provider object includes the following keys:

| Key                 | Description                                                     |
| ------------------- | --------------------------------------------------------------- |
| `id`                | Machine-readable unique identifier used internally.             |
| `displayName`       | Friendly provider label presented to end-users.                 |
| `protocol`          | `OIDC` or `SAML`. Determines required configuration fields.     |
| `enabled`           | Toggles provider availability without removing config.          |
| `icon`              | Reference to an icon asset or class name.                       |
| `config`            | Protocol-specific configuration options.                        |
| `attributesMapping` | Optional mapping rules for user profile normalization.          |
| `security`          | Optional enforcement rules (e.g., PKCE, algorithm constraints). |
| `metadata`          | Vendor metadata and classification information.                 |
| `tags`              | Free-form labels for categorization and tooling.                |

Providers are ordered arbitrarily; no ordering semantics are required.

---

### 2.3. OIDC Provider Schema

OIDC providers share a common configuration baseline:

```jsonc
{
  "protocol": "OIDC",
  "config": {
    "clientId": "...",
    "clientSecret": "...",
    "discoveryUrl": "https://.../.well-known/openid-configuration",
    "scopes": ["openid", "profile", "email"],
    "redirectUri": "https://app.example.com/auth/callback/provider",
    "logoutUri": "https://app.example.com/logout"
  }
}
```

#### OIDC Required Keys

* `clientId`
* `clientSecret`
* Either `discoveryUrl` or explicit `authUrl` + `tokenUrl`
* `redirectUri`

#### Optional Keys

* `logoutUri`
* `scopes`
* Additional vendor-specific values

---

### 2.4. SAML Provider Schema

SAML providers adhere to the following baseline structure:

```jsonc
{
  "protocol": "SAML",
  "config": {
    "entityId": "...",
    "entryPoint": "...",
    "cert": "...",
    "assertionConsumerServiceUrl": "https://app.example.com/auth/callback/provider"
  }
}
```

#### SAML Required Keys

* `entityId`
* `entryPoint`
* `cert`
* `assertionConsumerServiceUrl`

---

### 2.5. Attribute Mapping

Normalizing user identity attributes avoids provider-specific metadata leaking into the application layer.

Example:

```jsonc
{
  "attributesMapping": {
    "email": "email",
    "name": "name",
    "firstName": "given_name",
    "lastName": "family_name",
    "groups": "groups"
  }
}
```

Your application’s identity service consumes normalized attributes and attaches them to the user session or token.

---

### 2.6. Environment Variable Conventions

Secrets and tenant-specific configuration **must not** be stored in source-controlled JSON. Use environment expansions:

```
CLIENT_ID_MICROSOFT=...
CLIENT_SECRET_MICROSOFT=...
PROVIDER_GOOGLE_DISCOVERY=https://accounts.google.com/.well-known/openid-configuration
```

Then, within configuration modules:

```js
config.clientId = process.env.CLIENT_ID_MICROSOFT;
```

This practice is required for all providers.

---

### 2.7. Validation Layer

The repository includes (or should include) a validation stage triggered at startup or build-time:

Validation checks include:

* required fields per protocol
* URL formatting
* presence of secrets
* uniqueness of provider IDs
* absence of mutually conflicting configurations

If validation fails, the application must **fail fast** with diagnostic logs.

---

### 2.8. Adding a New Provider

Follow these steps:

1. **Determine protocol**: OIDC or SAML.
2. **Copy a template** from `config/templates/provider-oidc.json` or `config/templates/provider-saml.json`.
3. **Assign a unique `id`** (kebab-case only).
4. **Complete required fields** in the `config` block.
5. **Assign icons** and display names.
6. **Add environment variables** for credentials.
7. **Test validation** by running:

   ```bash
   npm run validate-config
   ```
8. **Run a login attempt** in a non-production environment.
9. **Submit a PR** for review.

---

### 2.9. Test Strategy

The identity configuration should be tested at multiple levels:

#### Unit Tests

* provider schema validations
* discovery document parsing
* attribute mapping normalization

#### Integration Tests

* live authorization redirects
* token parsing and verification
* SAML assertion flow (if applicable)

### Automated CI Checks

* config schema validation
* secret presence checks (CI-safe)
* linting of JSON/YAML configuration files

---

### 2.10. Security Requirements

All providers must comply with the following:

* **PKCE enabled** for public clients.
* **HTTPS-only** endpoints.
* **Rotation-capable secrets** for long-lived clients.
* **RS256 or stronger** ID token signing for OIDC.
* **SHA-256 signatures** for SAML.
* **No inline private keys** in repository files.

---

### 2.11. Directory Structure

A recommended structure:

```
config/
  federation/
    providers.json
    provider-templates/
      oidc-template.json
      saml-template.json
  validation/
    schema-oidc.json
    schema-saml.json
src/
  identity/
    federation-service.js
    mapping/
    protocols/
```

---

### 2.12. Roadmap & Future Enhancements

Planned improvements:

* CLI tool for adding new providers
* automated discovery validator for OIDC
* metadata ingestion for SAML IdPs
* provider health check dashboard
* schema versioning for backward compatibility

---

### 2.13. Support

For development-related queries, open an issue in the repository or contact the platform engineering team responsible for identity and access management.

---

## 3\. Interfaces & Implementation

To consume this data in the `ConfigService` or Frontend Init Logic, the following TypeScript interfaces are used.

### Core Interface

```typescript
export interface IAppConfig {
  system: {
    /** If true, blocks all non-admin access */
    maintenanceMode: boolean;
    /** Message displayed on the 503 Maintenance Page */
    maintenanceMessage: string;
    /** 'development' | 'staging' | 'production' */
    environment: string;
    /** The active API version */
    version: string;
  };
  
  features: {
    /** Can anonymous users create accounts? */
    publicRegistration: boolean;
    /** Is OAuth2 enabled globally? */
    socialLogin: boolean;
    /** List of active feature flags */
    betaFeatures: string[];
  };
  
  limits: {
    /** Max file size in MB for any upload */
    maxUploadSizeMB: number;
    /** Auto-logout time */
    defaultSessionTimeoutMinutes: number;
    /** Global API throttle limit */
    rateLimitPerMinute: number;
  };
  
  legal: {
    /** Current required TOS version */
    tosVersion: string;
    privacyPolicyUrl: string;
    termsUrl: string;
  };
}
```

-----

## 4\. System Usage & Logic

### Read Path (App Initialization)

1.  **Boot:** When the Nuxt server starts (or the SPA mounts), the first network request is to `GET /api/config`.
2.  **Fetch:** Backend reads `couchdb/system-config/appConfig.json`.
3.  **Hydration:** The frontend stores this in a Pinia/Vuex Store (`useConfigStore`).
4.  **Enforcement:**
      * *Maintenance Check:* If `maintenanceMode` is true, the Router redirects all navigation to `/maintenance`.
      * *Feature Guards:* Components check `config.features.betaFeatures.includes('ai')` before rendering experimental UI.

### Write Path (Admin Console)

1.  **Request:** System Owner toggles "Maintenance Mode" in the Admin Dashboard.
2.  **Validation:** The service ensures the schema is valid.
3.  **Persist:** The JSON file is overwritten in CouchDB.
4.  **Broadcast:** In a real production system, this update would trigger a WebSocket event or Cache Invalidation to update all connected clients instantly.

-----

## 5\. Developer Guide: Configuration Management

### 5.1 Adding a Feature Flag

To roll out a risky new feature (e.g., "New Checkout Flow"):

1.  Add the string `"new_checkout"` to the `betaFeatures` array in `appConfig.json`.
2.  In your Vue component:
    ```typescript
    <template>
      <NewCheckout v-if="config.features.betaFeatures.includes('new_checkout')" />
      <OldCheckout v-else />
    </template>
    ```
3.  Deploy code. The feature is hidden by default.
4.  When ready, update the JSON file to enable it.

### 5.2 Handling Maintenance Mode

If you need to take the site down:

1.  Set `"maintenanceMode": true`.
2.  Set `"maintenanceMessage": "Back in 15 mins"`.
3.  The API Middleware will essentially act as a "Circuit Breaker", rejecting all non-admin requests with `503 Service Unavailable`.

### 5.3 User Guide: Admin Settings

1.  Navigate to **System Admin \> Global Settings**.
2.  Use the toggles to enable/disable **Public Registration**.
3.  Update the **TOS Version** string to force all users to re-accept terms on their next login.
4.  Click **Save Global Config** to apply changes immediately across the platform.
