# CMS Schema Reference: `theme_definition`

**Version:** 1.0.0
**Context:** Content Management System (CMS) / Theme Engine
**Data Source:** `server-data/couchdb/cms/themes/{id}.json`
**Storage Engine:** CouchDB (Document Store)

## 1\. Overview

The `theme_definition` files are the **Visual Source of Truth** for the application. They contain a structured map of CSS variables that define colours, fonts, spacing, and border radii.

**Architectural Purpose:**

  * **Runtime Theming:** These JSON files are fetched by the frontend and converted into a `<style>` block at runtime, allowing instant theme switching without page reloads.
  * **Shadowing Support:** The structure supports hierarchical overrides (e.g., a "Dark Mode" theme can inherit from "Default" but override specific colour keys).
  * **Granular Control:** Separates "Brand Colours" (Primary/Secondary) from "Semantic Colours" (Success/Error/Info), ensuring accessible and consistent UI design.

-----

## 2\. Data Structure

The dataset is a single `ThemeDefinition` object per file.

**Canonical JSON (Snippet):**

```json
{
  "id": "1b9a6c4e83f027d5a2e8b1c6",
  "name": "Winter",
  "description": "The Winter theme, converted from theme-default.css.",
  "authorId": "5f47a3b1d91a6c2588d4e9f1",
  "readOnly": "true",
  "accessState": "public",
  "currentVersion": "1.1.0",
  "colours": {
    "brand-primary": {
      "default": "#3b82f6",
      "hover": "#60a5fa",
      "active": "#93c5fd",
      "disabled": "#1e3a8a"
    },
    "edge-success": {
      "default": "#22c55e",
      "hover": "#4ade80"
    }
    // ... extensive colour map
  },
  "typography": {
    "font-sans": "Inter, sans-serif",
    "font-mono": "Fira Code, monospace"
  },
  "spacing": {
    "unit": "0.25rem",
    "scale": [0, 1, 2, 4, 8, 16, 32]
  }
}
```

-----

## 3\. Interfaces & Implementation

To consume this data in the `ThemeRepository` or Frontend Style Engine, the following TypeScript interfaces are used.

### Core Interface

```typescript
export interface IThemeDefinition {
  /** Unique Identifier (UUID) matching the filename */
  id: string;
  
  /** Display name */
  name: string;
  
  /** Internal description */
  description: string;
  
  /** Creator ID */
  authorId: string;
  
  /** Metadata matching themesList.json */
  readOnly: boolean | "true" | "false";
  accessState: 'public' | 'private' | 'shared';
  publishState: 'draft' | 'published' | 'archived';
  currentVersion: string;
  versionHistory: IVersionRecord[];
  
  /** The Visual Definitions */
  colours: IColorPalette;
  typography: ITypographyConfig;
  spacing: ISpacingConfig;
  borderRadius: IBorderRadiusConfig;
}
```

### Sub-Interfaces

```typescript
export interface IColorPalette {
  [tokenName: string]: {
    default: string;   // The base colour (HEX/RGB)
    hover?: string;    // State: Hover
    active?: string;   // State: Active/Pressed
    selected?: string; // State: Selected/Focused
    visited?: string;  // State: Visited Link
    disabled?: string; // State: Disabled
  };
}

export interface ITypographyConfig {
  [tokenName: string]: string; // e.g. "font-sans": "Inter"
}

export interface ISpacingConfig {
  unit: string; // e.g., "4px" or "0.25rem"
  scale: number[];
}
```

-----

## 4\. System Usage & Logic

### Read Path (Applying a Theme)

1.  **Selection:** User selects "Winter Theme".
2.  **Fetch:** Backend reads `couchdb/cms/themes/1b9a6c4e83f027d5a2e8b1c6.json`.
3.  **Transformation (Frontend):** The Style Engine iterates over the `colours` object.
      * Converts `colours["brand-primary"]["default"]` -\> CSS Variable `--colour-brand-primary-default: #3b82f6`.
4.  **Injection:** These variables are injected into the `:root` or specific `.theme-scope` class in the DOM.

### Write Path (Editing a Theme)

1.  **Editor UI:** User uses a colour picker to change "Primary Colour".
2.  **State Update:** The frontend updates the JSON object in memory.
3.  **Preview:** The CSS variables update instantly via reactivity.
4.  **Save:** On save, the JSON is validated against the schema and written back to CouchDB.

-----

## 5\. Developer Guide: Creating Themes

### 5.1 Token Naming Convention

We follow a strict **Semantic Naming** convention, not a descriptive one.

  * **Good:** `brand-primary`, `edge-success`, `surface-panel`.
  * **Bad:** `blue-500`, `green-button`, `dark-background`.

This ensures that if you change "Primary" from Blue to Red, the variable name `brand-primary` remains accurate.

### 5.2 The "Edge" Concept

You will see keys starting with `edge-` (e.g., `edge-success`, `edge-warning`).

  * **Edge:** Refers to borders, outlines, or actionable text that defines the "edge" of a component.
  * **Surface:** Refers to backgrounds (`surface-ground`, `surface-card`).

### 5.3 User Guide: Using the Theme Editor

1.  Navigate to **Dashboard \> Settings \> Themes**.
2.  Click **"Create New"** to clone the Default theme.
3.  Use the **Colour Palettes** to adjust Brand colours.
4.  The **"Preview"** pane on the right will update in real-time.
5.  Click **"Publish"** to make it available to your Tenant members.
