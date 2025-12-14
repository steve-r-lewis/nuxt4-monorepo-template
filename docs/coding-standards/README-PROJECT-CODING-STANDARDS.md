# Project Coding Standards & Architecture

**Version:** 1.0.0
**Context:** Nuxt 4 Monorepo / Microservices Simulation
**Status:** Active

## 1\. Architectural Philosophy

This project implements a **Simulated Microservices Architecture** within a Monorepo. We prioritize **Separation of Concerns**, **Decoupling**, and **Testability** over development speed.

### 1.1 The Hexagonal Standard (Ports & Adapters)

We strictly follow **Hexagonal Architecture** to decouple our business logic from technical implementations.

* **Ports (Interfaces):** Define *what* the application needs (e.g., `IUserAccountRepository`). These live in the Domain/Layer.
* **Adapters (Implementations):** Define *how* the application fulfills that need (e.g., `FileSystemUserAccountAdapter`). These live in the Infrastructure layer.
* **Services:** Contain pure business logic. They depend only on **Ports** (Interfaces), never on concrete **Adapters**.

**Rationale:** This allows us to swap the entire backend (e.g., from FileSystem to Firebase or SQL) without changing a single line of Business Logic code.

-----

## 2\. Directory Structure

We adhere to a **Core vs. Domain** split to organize code.

### 2.1 The Core (`~/server/`)

Contains abstract base classes, shared middleware, and generic utilities that are agnostic to business features.

* **Usage:** If it can be reused across *any* project (e.g., a Logger, a Base Class), it goes here.
* **Forbidden:** Business logic (e.g., "User Login") is strictly forbidden in Core.

### 2.2 The Layers (`~/layers/{domain}/`)

Contains self-contained business domains.

* **Structure:** Each layer effectively mirrors the root structure (`server/`, `tests/`, `components/`).
* **Encapsulation:** A layer should own its Types, Services, and Adapters.
* **Rationale:** Keeps the application modular. We can delete a layer (e.g., `social-graph`) without breaking the core application.

-----

## 3\. Naming Conventions

Naming is critical for cognitive load. We follow these rules strictly.

### 3.1 Files & Directories

| Type | Convention | Example | Rationale |
| :--- | :--- | :--- | :--- |
| **Directories** | `kebab-case` | `user-manager`, `file-system` | Standard OS compatibility and URL mapping. |
| **Classes/Files** | `PascalCase` | `AuthenticationService.ts` | Matches standard TypeScript Class naming. |
| **Utilities** | `camelCase` | `formatDate.ts` | Indicates a functional export, not a class. |

### 3.2 Semantic Suffixes

Class names must describe **Pattern + Role**.

* **Bad:** `User.ts`, `FileSystem.ts`
* **Good:** `FileSystemUserAccountAdapter.ts`
  * `FileSystem` (Technology)
  * `UserAccount` (Entity)
  * `Adapter` (Pattern Role)

**Rationale:** "User" is ambiguous. Is it a Type? A Service? A Component? Explicit suffixes eliminate ambiguity.

### 3.3 Interfaces

All Interfaces must be prefixed with `I`.

* **Example:** `IUserAccountRepository`, `IUserProfile`.
* **Rationale:** Instantly distinguishes Contracts (Interfaces) from Implementations (Classes) in import statements.

-----

## 4\. Code Organization Rules

### 4.1 The "Adapter" Directory

We do **not** use the folder name `repositories` for implementation code.

* **Correct:** `~/server/adapters/file-system/`
* **Incorrect:** `~/server/repositories/file-system/`

**Rationale:** "Repository" refers to the *Contract* (Interface). "Adapter" refers to the *Implementation Code*. Using `adapters/` allows us to have multiple implementations (e.g., `file-system`, `firebase`, `postgres`) side-by-side cleanly.

### 4.2 Dependency Injection (Service Locator)

* **Rule:** Services must never instantiate Adapters directly using `new`.
* **Pattern:** Services import the **Interface** types. The wiring happens in `appContainer.ts`.
* **Rationale:** Allows us to inject Mock Adapters during testing without refactoring the Service.

### 4.3 Documentation Headers (DocBlocks)

Every file must start with a standardized JSDoc header., we also have docBlock conventions for PowerShell scripts and Vue scripts.

```typescript
/**
 * ================================================================================
 *
 * @project:    @monorepo/{layerName}
 * @file:       ~/layers/{layerName}/path/to/file/{filename}
 * @version:    V1.1.0
 * @createDate: 2025 Nov 20
 * @createTime: 00:32
 * @author:     Steve R Lewis
 *
 * ================================================================================
 *
 * @description:
 * Useful description of the files purpose and architecture.
 *
 * ================================================================================
 *
 * @notes: Revision History
 * 
 * V1.1.0, yyyyMMdd-hh:mm
 * Short message describing the change.
 *
 * V1.0.0, 20251120-00:32
 * Initial creation and release of {filename}
 *
 * ================================================================================
 */
```

```vue
/**
* ================================================================================
*
* @project:    @monorepo/{layerName}
* @file:       ~/layers/{layerName}/path/to/file/{filename}
* @version:    V1.1.0
* @createDate: 2025 Nov 20
* @createTime: 00:32
* @author:     Steve R Lewis
*
* ================================================================================
*
* @description:
* Useful description of the files purpose and architecture.
*
* ================================================================================
*
* @notes: Revision History
*
* V1.1.0, yyyyMMdd-hh:mm
* Short message describing the change.
*
* V1.0.0, 20251120-00:32
* Initial creation and release of {filename}
*
* ================================================================================
*/
```

```powershell
#!/usr/bin/env pwsh

<#
 ================================================================================

 @project:    @monorepo/{layerName}
 @file:       ~/layers/{layerName}/path/to/file/{filename}
 @version:    V1.1.0
 @createDate: 2025 Nov 20
 @createTime: 00:32
 @author:     Steve R Lewis

 ================================================================================

 @description:
 Useful description of the files purpose and architecture.

 ================================================================================

 @notes: Revision History
 
 V1.1.0, yyyyMMdd-hh:mm
 Short message describing the change.

 V1.0.0, 20251120-00:32
 Initial creation and release of {filename}

 ================================================================================
#>
```

-----

## 5\. Testing Strategy

We use **Vitest** for unit and integration testing.

### 5.1 Co-Location

Tests for a Layer must reside **within that Layer**.

* **Code:** `~/layers/auth/server/services/AuthService.ts`
* **Test:** `~/layers/auth/tests/server/services/AuthService.test.ts`

**Rationale:** Keeps the layer portable. If we move the layer to another repo, the tests travel with it.

### 5.2 Mocking

* **Rule:** Unit tests for Services must **mock** the Repositories/Adapters.
* **Tool:** Use `vi.mock()` to intercept calls.
* **Rationale:** We are testing the *Business Logic*, not the *Disk I/O*. Testing the file system belongs in the Adapter tests, not the Service tests.

-----

## 6\. Data Layer (Simulated Polyglot)

We simulate a complex infrastructure using a directory-based mock store.

* **Rule:** Respect the "Container" boundaries.
* **PostgreSQL (`/postgresql`):** Transactional data only (Auth, Billing).
* **CouchDB (`/couchdb`):** Document data only (Profiles, Content).
* **Memgraph (`/memgraph`):** Graph edges only.
