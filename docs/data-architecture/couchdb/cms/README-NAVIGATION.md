# CMS Schema Reference: `navigation`

**Version:** 1.0.0
**Context:** Content Management System (CMS)
**Data Source:** `server-data/couchdb/cms/navigation.json`
**Storage Engine:** CouchDB (Document Store)

## 1\. Overview

The `navigation.json` file acts as the **Sitemap Definition** for the authenticated application dashboard. Instead of hard-coding menu links in the frontend Vue/Nuxt components, the application fetches this JSON object at runtime.

**Architectural Purpose:**

  * **Dynamic Updates:** Allows the "System Owner" to reorder menus or rename labels without deploying new code.
  * **Decoupling:** Separates the *Presentation Logic* (Sidebar Component) from the *Information Architecture* (Menu Data).
  * **Polyglot Integration:** Stored in **CouchDB** because navigation trees are non-relational, hierarchical documents that benefit from fast, schema-less read operations.

---

## 2\. Data Structure

The dataset is a flat array of `NavigationItem` objects. In future versions, this supports nested children for sub-menus.

**Canonical JSON:**

```json
[
  {
    "label": "Dashboard",
    "to": "/account",
    "icon": "lucide:home"
  },
  {
    "label": "Theme Manager",
    "to": "/account/themes",
    "icon": "lucide:palette"
  },
  {
    "label": "Users & Groups",
    "to": "/account/users",
    "icon": "lucide:users"
  },
  {
    "label": "Permissions",
    "to": "/account/permissions",
    "icon": "lucide:shield"
  },
  {
    "label": "Settings",
    "to": "/account/settings",
    "icon": "lucide:settings"
  }
]
```

---

## 3\. Interfaces & Implementation

To consume this data in the `CMSRepository` or Frontend Components, the following TypeScript interfaces are used.

### Core Interface

```typescript
export interface INavigationItem {
  /** The text displayed to the user */
  label: string;
  
  /** The internal route path (Vue Router) or external URL */
  to: string;
  
  /** * The icon identifier string. 
   * Format: "{library}:{icon_name}"
   * Example: "lucide:home"
   */
  icon: string;
  
  /** (Optional) Required permission to view this item */
  permission?: string;
  
  /** (Optional) Nested sub-menu items */
  children?: INavigationItem[];
}

export type NavigationTree = INavigationItem[];
```

---

## 4\. System Usage & Logic

### Read Path (Rendering the Menu)

1.  **App Init:** When the Layout component mounts (e.g., `layouts/dashboard.vue`), the **CMS Service** requests the navigation tree.
2.  **Fetch:** Backend reads `couchdb/cms/navigation.json`.
3.  **Optimization (Valkey):** The response is cached in Valkey (Redis) to prevent disk reads on every page transition.
4.  **Filtering (RBAC):** *Critical Security Step.* The frontend or BFF (Backend for Frontend) iterates through the list.
      * *Check:* Does the user have the `permission` required for this item?
      * *Result:* If No, the item is removed from the array before rendering.
5.  **Render:** The Sidebar component iterates over the filtered array to generate `<NuxtLink>` elements.

### Write Path (Updating the Menu)

1.  **Admin Action:** A System Administrator uses the "Menu Editor" UI.
2.  **Validation:** The **CMS Service** ensures strict schema compliance (e.g., `to` must start with `/` or `http`).
3.  **Persist:** The updated JSON array replaces the document in **CouchDB**.
4.  **Cache Invalidation:** The `navigation` key in **Valkey** is flushed to ensure all users see the new menu immediately.

---

## 5\. Standards & Best Practices

| Standard | Requirement | Implementation |
| :--- | :--- | :--- |
| **WCAG 2.1** | **Navigation Consistency** | Centralizing the menu ensures a consistent navigation order across the entire platform, meeting Success Criterion 3.2.3. |
| **Microservices** | **External Configuration** | Moving navigation out of code and into the CMS Service (CouchDB) adheres to the "Externalized Configuration" pattern. |
| **OWASP** | **Access Control** | While the *list* is public, the *access* to the routes defined in `to` must still be protected by Middleware. Hiding a menu item is UX, not security. |

---

## 6\. Developer Considerations

1.  **Icon Library:** The system uses `lucide:` prefixes. If you add a new item with `fa:user`, ensure the frontend Icon Component is configured to handle FontAwesome, or the icon will fail to render.
2.  **Route Safety:** Changing a `to` path in this JSON file does **not** create a redirect. If you rename `/account/settings` to `/account/config`, you must ensure the Vue Page actually exists at that path.
3.  **Caching:** If you edit this file manually during development, you may need to restart the mock server or clear your browser cache to see changes.

---

