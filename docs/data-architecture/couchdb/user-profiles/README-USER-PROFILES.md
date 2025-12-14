# Profile Schema Reference: `userProfiles`

**Version:** 2.0.0
**Context:** User Profile Service / Social Graph
**Data Source:** `server-data/couchdb/user-profiles/userProfiles.json`
**Storage Engine:** CouchDB (Document Store)

## 1\. Overview

The `userProfiles.json` file serves as the **Public Persona Registry** for the platform. Unlike the `userAccounts` dataset (which is a secure Identity Vault), this file contains data that is meant to be shared, searched, and rendered in the UI.

**Architectural Purpose:**

  * **Context Engine:** Stores user preferences (Theme, Locale, Timezone) that drive the UI rendering logic.
  * **Social Discovery:** Holds the Bio, Skills, and Social Links used by the Search Engine to find people.
  * **Privacy Enforcement:** Defines granular visibility rules (e.g., "Show my Bio to everyone, but my Location only to friends").
  * **Performance:** Includes pre-calculated metrics (`followersCount`) to avoid expensive database joins on high-traffic pages.

-----

## 2\. Data Structure

The dataset is an array of `UserProfile` objects.

**Canonical JSON (Example: System Owner):**

```json
{
  "id": "7a8b9c0d-1e2f-3a4b-5c6d-7e8f9a0b1c2d",
  "userId": "5f47a3b1d91a6c2588d4e9f1",
  "displayName": "System Owner",
  "slug": "system-owner",
  "avatar": "lucide:shield-alert",
  "profilePhotoURL": "https://placehold.co/200x200/EFEFEF/AAAAAA?text=SO",
  "bio": "The root administrator of the web application platform.",
  "metadata": {
    "version": 4,
    "profileScore": 100,
    "isTrending": false
  },
  "metrics": {
    "followersCount": 1250,
    "followingCount": 40,
    "connectionsCount": 500,
    "postsCount": 120,
    "reputationScore": 99
  },
  "availability": {
    "status": "dnd",
    "message": "System Maintenance",
    "lastActive": "2025-01-09T12:00:00Z"
  },
  "socialLinks": {
    "website": "https://platform.com",
    "github": "https://github.com/platform-owner"
  },
  "skills": ["System Architecture", "Security", "DevOps"],
  "details": {
    "personal": {
      "dob": "1980-01-01",
      "gender": "prefer_not_to_say",
      "pronouns": "they/them",
      "relationshipStatus": "married"
    },
    "location": {
      "city": "London",
      "country": "United Kingdom",
      "timezone": "Europe/London"
    },
    "professional": {
      "education": [
        {
          "institution": "University of Tech",
          "degree": "MSc Computer Science",
          "year": 2005
        }
      ],
      "workHistory": [
        {
          "company": "Tech Corp",
          "position": "CTO",
          "years": "2010-Present"
        }
      ]
    }
  },
  "preferences": {
    "themeId": "",
    "themeMode": "dark",
    "locale": "en-GB",
    "notifications": {
      "email": { "marketing": false, "security": true, "updates": true },
      "push": { "mentions": true, "messages": true }
    },
    "lastActiveTenantId": "5f47a3b1d91a6c2588d4e9f1"
  },
  "onboarding": {
    "tourCompleted": true,
    "hasCreatedFirstTenant": true,
    "dismissedBanners": []
  },
  "privacy": {
    "globalVisibility": "private",
    "sections": {
      "profilePhoto": "public",
      "bio": "public",
      "socialLinks": "public",
      "skills": "public",
      "personalDetails": "private",
      "location": "connections",
      "professional": "public"
    },
    "allowedCircles": ["family", "executives"],
    "cookieConsents": {
      "policyVersion": "1.0",
      "necessary": { "accepted": true, "acceptedAt": "2025-01-01T09:00:00Z" },
      "functional": { "accepted": true, "acceptedAt": "2025-01-01T09:00:00Z" },
      "marketing": { "accepted": false, "acceptedAt": null }
    }
  },
  "services": {
    "subscription": {
      "planId": "tier_enterprise_unlimited",
      "status": "active",
      "billingPeriodStart": "2025-01-01T00:00:00Z",
      "billingPeriodEnd": "2099-12-31T23:59:59Z"
    },
    "quotas": {
      "tenants": { "limit": -1, "used": 5 },
      "storage": { "limitGB": -1, "usedGB": 1024 }
    },
    "features": ["system_admin", "audit_logs_full", "white_labeling", "sso_enforced"]
  }
}
```

-----

## 3\. Interfaces & Implementation

To consume this data in the `ProfileRepository` or Frontend Profile Page, the following TypeScript interfaces are used.

### Core Interface

```typescript
export interface IUserProfile {
  /** Unique Profile ID (UUID) */
  id: string;
  /** Links back to the Auth User ID */
  userId: string;
  
  /** Public display name */
  displayName: string;
  /** URL-friendly handle (e.g., @steve-lewis) */
  slug: string;
  
  /** Icon reference or Image URL */
  avatar: string;
  profilePhotoURL: string;
  
  /** Short text summary */
  bio: string;
  
  /** Caching & Gamification Metadata */
  metadata: IProfileMetadata;
  
  /** Pre-calculated Social Counters */
  metrics: IProfileMetrics;
  
  /** Real-time Status */
  availability: IAvailabilityStatus;
  
  /** External Links Map */
  socialLinks: Record<string, string>;
  
  /** Array of tags */
  skills: string[];
  
  /** Rich Personal Data */
  details: IProfileDetails;
  
  /** UI & Notification Settings */
  preferences: IProfilePreferences;
  
  /** UX State */
  onboarding: IOnboardingState;
  
  /** Security & Visibility Control */
  privacy: IPrivacyConfig;
  
  /** Entitlements & Billing */
  services: IServiceProvisioning;
}
```

### Sub-Interfaces

```typescript
export interface IProfileDetails {
  personal: {
    dob: string | null; // YYYY-MM-DD
    gender: string | null;
    pronouns: string | null;
    relationshipStatus: string | null;
  };
  location: {
    city: string | null;
    country: string | null;
    timezone: string; // IANA
  };
  professional: {
    education: IEducationRecord[];
    workHistory: IWorkRecord[];
  };
}

export interface IPrivacyConfig {
  globalVisibility: 'public' | 'private' | 'hidden';
  sections: {
    [key in 'bio' | 'profilePhoto' | 'socialLinks' | 'skills' | 'personalDetails' | 'location' | 'professional']: 'public' | 'private' | 'connections';
  };
  allowedCircles: string[];
  cookieConsents: ICookieConsent;
}

export interface IProfileMetrics {
  followersCount: number;
  followingCount: number;
  connectionsCount: number;
  postsCount: number;
  reputationScore: number;
}
```

-----

## 4\. System Usage & Logic

### Read Path (Viewing a Profile)

1.  **Request:** `GET /api/profile/:slug`.
2.  **Lookup:** The backend searches `userProfiles.json` for a matching `slug` or `userId`.
3.  **Privacy Filter:** The Service checks the requester's relationship to the profile owner (via `memgraph/social-graph`).
      * *If Friend:* Returns fields marked `public` AND `connections`.
      * *If Stranger:* Returns only fields marked `public`.
      * *If Self:* Returns everything.
4.  **Response:** The filtered JSON object is sent to the client.

### Write Path (Updating Settings)

1.  **Action:** User toggles "Dark Mode" or updates "Bio".
2.  **Transaction:**
      * Updates the specific field in the JSON document.
      * Increments `metadata.version` (for cache busting).
      * Logs the change to `opensearch/audit-logs`.
3.  **Broadcast:** If "Availability" changed, a WebSocket event notifies connected friends.

-----

## 5\. Developer Guide: Profile Management

### 5.1 Privacy Logic

You must **never** return the raw `userProfiles.json` object directly to a client unless the requester is the owner. Always pass it through the `ProfilePrivacyService`.

**Example Logic:**

```typescript
if (privacy.sections.location === 'private' && requester.id !== profile.userId) {
  delete profile.details.location;
}
```

### 5.2 Metrics Handling

Do **not** calculate `followersCount` by counting records in the `relationships` table on every request.

  * **Read:** Trust the `metrics.followersCount` field in this file.
  * **Write:** When a user follows someone, a background worker should update the `relationships` table AND increment this counter in `userProfiles.json`.

### 5.3 User Guide: Profile Customization

1.  **Edit Profile:** Click your avatar \> **Settings**.
2.  **Privacy:** Go to the **Privacy** tab to hide your D.o.B. or Location from the public.
3.  **Theme:** Use the **Appearance** tab to switch between Light/Dark modes or select a custom Tenant Theme.
4.  **Notifications:** Configure email digests vs push alerts in the **Notifications** tab.
