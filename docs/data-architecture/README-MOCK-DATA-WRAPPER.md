# Mock Data Wrapper Specification

This document defines the structural convention for all mock data files within the development environment (`~/backend-mock-data-store/`).

To support our **Polyglot Persistence Architecture** and **Service Locator Pattern**, raw data arrays are wrapped in a standardized JSON envelope. This wrapper provides self-documenting schema definitions, production mapping context, and version control history directly within the data file.

-----

## 1\. The Layout Convention

Every mock data file follows a strict "Double-Metadata Envelope" structure. This separates the definition of the *schema* from the definition of the *payload*.

### 1.1 JSON Structure

```json
{
  "metadataEntity": {
    "description": "Human-readable intent of this file.",
    "developmentTargetFile": "Path to this file in the dev repo.",
    "productionPlatform": "Target DB Technology (e.g., PostgreSQL, CouchDB).",
    "schemaVersion": "SemVer string (e.g., 2.0.0).",
    "createdAt": "ISO Timestamp.",
    "revisionHistory": [ ... ]
  },
  "metadataContent": {
    "dataDomain": "Domain Name (e.g., userAccounts).",
    "recordCount": "Integer count of items in the records array.",
    "notes": "Critical security or usage warnings."
  },
  "records": [
    { ... },
    { ... }
  ]
}
```

### 1.2 Component Definitions

| Component | Purpose | Developer Utility |
| :--- | :--- | :--- |
| **`metadataEntity`** | **The Schema Definition.** Describes the "Shape" and "Intent" of the data. It answers: *"What is this file trying to simulate?"* | Allows the Mock Service Provider to auto-configure. For example, seeing `productionPlatform: "PostgreSQL"` tells the mock engine to enforce strict relational integrity checks, whereas `CouchDB` allows flexible schemas. |
| **`metadataContent`** | **The Payload Stats.** Describes the specific "Instance" of data currently loaded. | Provides instant validation (e.g., `"recordCount": 6`). If the `records` array has 5 items but metadata says 6, the test suite can throw a "Corrupt Data" warning immediately. |
| **`records`** | **The Data.** The raw array of entities. | This is the only part that is eventually returned to the application logic (after unwrapping). |

-----

## 2\. Purpose & Function in Development

In a Service Locator pattern, the frontend is agnostic to the backend implementation. This wrapper empowers the **Mock Data Providers** to act as intelligent proxies rather than dumb file readers.

1.  **Auto-Configuration:** A generic `MockRepository` can read `metadataEntity.productionPlatform` to decide how to behave.
      * *If "PostgreSQL":* The repository can simulate generic SQL latency (e.g., 20ms) and strict type checking.
      * *If "CouchDB":* The repository can simulate eventual consistency or document collisions.
2.  **Schema Versioning:** The `schemaVersion` field prevents "silent failures."
      * *Scenario:* A developer updates the `UserAccount` interface in TypeScript but forgets to update the JSON.
      * *Safeguard:* The application bootstrapper checks `Store.version` against `JSON.metadataEntity.schemaVersion`. If they mismatch, the app alerts the developer to migrate their data.
3.  **Audit Trail:** The `revisionHistory` array replaces external "Change Logs." Developers can see exactly *why* a field was added (e.g., "Added `upt_tenant_id` for performance optimization") without leaving the IDE.

-----

## 3\. Mapping to the Polyglot Backend

This wrapper is the **Bridge** between our file-system mock and the complex production topology.

### 3.1 Production Exclusion

**Crucial Rule:** The `metadataEntity` and `metadataContent` objects are **artifacts of the development environment**.

  * **In Dev:** The Mock Service reads the file, parses the metadata for configuration, and then extracts the `records`.
  * **In Production:** The real API (PostgreSQL/CouchDB) returns *only* the data (the contents of `records`). It does *not* send metadata wrappers.
  * **Implementation Note:** Your Mock Service **MUST** unwrap the `records` array before returning data to the frontend application. Failing to do so will cause the frontend to break when it connects to the real production API.

### 3.2 Platform Specifics

  * **PostgreSQL (`userAccounts.json`):** The wrapper reminds us that these records are "Rows in a Table." The Mock Service should enforce unique ID constraints across the `records` array.
  * **CouchDB (`userProfiles.json`):** The wrapper reminds us that these are "Documents." The `recordCount` helps simulate pagination, as CouchDB `_all_docs` endpoints return total counts differently than SQL `COUNT(*)`.

-----

## 4\. Usage Guidelines

### 4.1 Reading Data

Do not import the JSON file directly into a Vue Component. Always use the **Repository/Service Layer**.

  * **Bad:** `import data from './userAccounts.json'; const users = data.records;`
  * **Good:** `const users = await userRepository.getAll();` (The repository handles the unwrapping).

### 4.2 Updating Data

When modifying the mock data structure (e.g., adding a new field to `UserAccount`):

1.  **Update the Interface:** Modify the TypeScript interface in the Store.
2.  **Increment Version:** Update `metadataEntity.schemaVersion` (e.g., 2.0.0 -\> 2.1.0).
3.  **Add History:** Add a new entry to `metadataEntity.revisionHistory` explaining *why* the change was made.
4.  **Update Records:** Apply the new field to all objects in the `records` array.