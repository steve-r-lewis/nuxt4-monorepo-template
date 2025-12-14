This is the formal technical documentation for the **Theme Metadata Layer**.

It details how the visual theming system is registered, versioned, and shared across the **Polyglot Architecture**.

-----

# CMS Schema Reference: `themesList`

**Version:** 1.0.0
**Context:** Content Management System (CMS) / Theme Engine
**Data Source:** `server-data/couchdb/cms/themesList.json`
**Storage Engine:** CouchDB (Document Store)

## 1\. Overview

The `themesList.json` file serves as the **Master Registry** for all visual themes available in the platform. It does *not* contain the actual CSS variables (those live in `themes/{id}.json`). Instead, it holds the metadata required to list, filter, and manage access to themes.

**Architectural Purpose:**

  * **Discovery:** Allows the frontend to render a "Theme Gallery" without fetching heavy CSS payloads.
  * **Access Control:** Defines *who* (User or Tenant) can see or use a specific theme via `sharedWithUser` and `sharedWithTenant`.
  * **Versioning:** Tracks the lifecycle (`currentVersion`, `versionHistory`) of a theme, allowing for rollbacks and safe updates.

-----

## 2\. Data Structure

The dataset is an array of `ThemeMetadata` objects.

**Canonical JSON:**

```json
[
  {
    "id": "dJKnu457dh387dgasdjgysaH",
    "name": "Default Theme",
    "description": "Default fallback theme providing a 'Fresh' (Muted Green & Dusty Lavender) palette.",
    "ownerId": "5f47a3b1d91a6c2588d4e9f1",
    "sharedWithUser": [
      {
        "userID": "5f47a3b1d91a6c2588d4e9f1",
        "userPermission": ["theme:select", "theme:read"]
      }
    ],
    "sharedWithTenant": [
      {
        "tenantID": "5f47a3b1d91a6c2588d4e9f1",
        "tenantPermission": ["theme:select"]
      }
    ],
    "readOnly": "true",
    "accessState": "public",
    "publishState": "published",
    "currentVersion": "1.2.0",
    "versionHistory": [
      {
        "version": "1.0.0",
        "versionDate": "2025-10-18T01:00:00.000Z",
        "versionNote": "Initial Release",
        "editorId": "5f47a3b1d91a6c2588d4e9f1"
      }
    ],
    "updated": "2025-12-07T02:10:48.609Z"
  }
]
```

-----

## 3\. Interfaces & Implementation

To consume this data in the `ThemeRepository` or Frontend Components, the following TypeScript interfaces are used.

### Core Interface

```typescript
export interface IThemeMetadata {
  /** Unique Identifier (UUID or nanoid) */
  id: string;
  
  /** Display name shown in the gallery */
  name: string;
  
  /** Short summary of the visual style */
  description: string;
  
  /** The User ID of the creator/maintainer */
  ownerId: string;
  
  /** List of users with specific rights to this theme */
  sharedWithUser: IThemeUserShare[];
  
  /** List of tenants (workspaces) with rights to this theme */
  sharedWithTenant: IThemeTenantShare[];
  
  /** If true, the theme cannot be modified (System Themes) */
  readOnly: boolean | "true" | "false"; 
  
  /** Visibility scope: 'public' | 'private' | 'shared' */
  accessState: 'public' | 'private' | 'shared';
  
  /** Lifecycle state: 'draft' | 'published' | 'archived' */
  publishState: 'draft' | 'published' | 'archived';
  
  /** SemVer string of the active version */
  currentVersion: string;
  
  /** Audit trail of changes */
  versionHistory: IVersionRecord[];
  
  /** ISO 8601 Timestamp of last modification */
  updated: string;
}
```

### Sub-Interfaces

```typescript
export interface IThemeUserShare {
  userID: string;
  userPermission: ThemePermission[]; // e.g., "theme:select", "theme:update"
}

export interface IThemeTenantShare {
  tenantID: string;
  tenantPermission: ThemePermission[];
}

export interface IVersionRecord {
  version: string;      // "1.0.0"
  versionDate: string;  // ISO 8601
  versionNote: string;  // Commit message
  editorId: string;     // Who made the change
}

export type ThemePermission = 
  | 'theme:create' 
  | 'theme:read' 
  | 'theme:update' 
  | 'theme:delete' 
  | 'theme:select';
```

-----

## 4\. System Usage & Logic

### Read Path (Theme Gallery)

1.  **Request:** User opens "Theme Manager".
2.  **Fetch:** Backend reads `couchdb/cms/themesList.json`.
3.  **Filtering (ACL):** The service filters the list based on the requesting context:
      * **Public Themes:** `accessState === 'public'` -\> Include.
      * **Owned Themes:** `ownerId === currentUser.id` -\> Include.
      * **Shared Themes:** User ID exists in `sharedWithUser` OR Current Tenant ID exists in `sharedWithTenant`.
4.  **Render:** Returns the filtered array metadata (Names, Descriptions, Versions) to the frontend.

### Write Path (Creating/Updating a Theme)

1.  **Create:** User clicks "New Theme".
2.  **Action:**
      * Generates a new ID (e.g., `theme_123`).
      * Creates a new file: `couchdb/cms/themes/theme_123.json` (The CSS Variables).
      * Appends a new record to `couchdb/cms/themesList.json` (The Metadata).
3.  **Select:** User clicks "Apply".
      * The system updates the `tenant-aggregates/[tenantId].json` file, setting `activeThemeId: "theme_123"`.

-----

## 5\. Developer Guide: Theme Management

### 5.1 Adding a System Theme

To add a built-in theme (like "Dark Mode Default"):

1.  Create the definition file in `themes/` (e.g., `dark-default.json`).
2.  Add an entry to `themesList.json`.
3.  **Crucial:** Set `readOnly: "true"` and `accessState: "public"`. This prevents users from accidentally deleting it.

### 5.2 Handling Permissions

The `sharedWithUser` and `sharedWithTenant` arrays are **Access Control Lists (ACLs)**.

  * **`theme:select`**: The user can *apply* this theme to their dashboard.
  * **`theme:update`**: The user can *edit* the colors/fonts of this theme.
  * **`theme:delete`**: The user can *remove* this theme entirely.

*Best Practice:* When a user creates a custom theme, automatically grant them all permissions (`*`). When sharing a theme with a team, grant only `theme:select`.

### 5.3 Versioning Strategy

When updating a theme:

1.  Do **not** overwrite `currentVersion` immediately.
2.  Push the *current* state to `versionHistory`.
3.  Increment `currentVersion`.
4.  Update the `updated` timestamp.
    This allows the "Revert" button in the UI to function correctly by reading from the history array.
