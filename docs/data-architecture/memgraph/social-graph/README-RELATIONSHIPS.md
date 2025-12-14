# Social Schema Reference: `relationships`

**Version:** 1.0.0
**Context:** Social Service / Graph Engine
**Data Source:** `server-data/memgraph/social-graph/relationships.json`
**Storage Engine:** Memgraph (Graph Database)

## 1\. Overview

The `relationships.json` file acts as the **Edge Store** for the platform. It does not store user details (names, avatars); instead, it stores the *connections* between entities. This mimics a Graph Database structure where Nodes (Users) are connected by Edges (Relationships).

**Architectural Purpose:**

  * **Deep Traversals:** Enables queries like "Show me posts from friends of friends" or "Find mutual connections" which are computationally expensive in SQL.
  * **Context Awareness:** Supports relationships that only exist within a specific Tenant (e.g., "Colleague at Beta Inc").
  * **Access Control:** Drives the Privacy Engine. If `rel.type === 'block'`, all interaction is severed.

-----

## 2\. Data Structure

The dataset is an array of `RelationshipEdge` objects.

**Canonical JSON:**

```json
[
  {
    "id": "rel_001",
    "sourceUserId": "5f47a3b1d91a6c2588d4e9f1",
    "targetUserId": "044dedcfffefa5956a0c5226",
    "type": "connection",
    "status": "accepted",
    "contextId": "global",
    "createdAt": "2025-01-05T10:00:00Z"
  },
  {
    "id": "rel_003",
    "sourceUserId": "9876543210fedcba98765432",
    "targetUserId": "5f47a3b1d91a6c2588d4e9f1",
    "type": "follower",
    "status": "active",
    "contextId": "global",
    "createdAt": "2025-01-06T12:00:00Z"
  },
  {
    "id": "rel_004",
    "sourceUserId": "8a1b2c3d4e5f678901234567",
    "targetUserId": "5f47a3b1d91a6c2588d4e9f1",
    "type": "colleague",
    "status": "active",
    "contextId": "aaaaaaaaaaaaaaaaaaaaaaaa", // Tenant ID
    "createdAt": "2025-01-02T09:00:00Z"
  }
]
```

-----

## 3\. Interfaces & Implementation

To consume this data in the `SocialRepository` or Privacy Service, the following TypeScript interfaces are used.

### Core Interface

```typescript
export interface IRelationshipEdge {
  /** Unique Edge ID */
  id: string;
  
  /** The Actor (Who initiated the link) */
  sourceUserId: string;
  
  /** The Subject (Who is being linked to) */
  targetUserId: string;
  
  /** The nature of the link */
  type: RelationshipType;
  
  /** State of the link */
  status: 'pending' | 'accepted' | 'active' | 'rejected' | 'blocked';
  
  /** Scope of the relationship */
  contextId: string | 'global';
  
  /** ISO 8601 Timestamp */
  createdAt: string;
}

export type RelationshipType = 
  | 'connection' // Bidirectional (Friend/LinkedIn)
  | 'follower'   // Unidirectional (Twitter)
  | 'colleague'  // Organizational (Team Member)
  | 'block'      // Negative (Safety)
  | 'mute';      // Negative (Content)
```

-----

## 4\. System Usage & Logic

### Read Path (Privacy Check)

1.  **Request:** User A tries to view User B's profile.
2.  **Lookup:** Backend queries Memgraph:
    `MATCH (a:User {id: 'A'})-[r]-(b:User {id: 'B'}) RETURN r`
3.  **Logic:**
      * If `type === 'block'`, return 404 (Invisible).
      * If `type === 'connection'`, allow viewing "Friends Only" content.
      * If no relationship, allow "Public" content only.

### Write Path (Sending a Friend Request)

1.  **Action:** User A clicks "Connect" on User B.
2.  **Transaction:**
      * Create Edge: `source: A`, `target: B`, `type: connection`, `status: pending`.
      * Send Notification to User B.
3.  **Acceptance:** User B accepts.
      * Update Edge: `status: accepted`.
      * (Optimization) Increment `metrics.connectionsCount` in **CouchDB** for both users.

-----

## 5\. Developer Guide: Social Graph

### 5.1 Bidirectional vs. Unidirectional

  * **Connections:** Are inherently bidirectional. If A connects to B, B is connected to A. However, in the JSON, this is often stored as *two* records (`A->B` and `B->A`) for easier indexing, or one record with a logic wrapper.
      * *Mock Implementation:* We store **two** records for accepted connections to simplify lookup logic (`sourceUserId` is always the "current user").
  * **Follows:** Are unidirectional. A follows B does not mean B follows A.

### 5.2 Context Awareness

The `contextId` field is critical for enterprise features.

  * `global`: This is a personal friendship. It persists everywhere.
  * `[TenantID]`: This is a professional link. If User A leaves the company (Tenant), this link effectively "disappears" or becomes inactive, without deleting the personal data.

### 5.3 User Guide: Managing Connections

1.  **My Network:** Navigate to **Profile \> Connections** to see a list of all `status: accepted` links where you are the `source`.
2.  **Requests:** Check **Notifications** for `status: pending` items where you are the `target`.
3.  **Blocking:** To block a user, visit their profile and select **Block**. This creates a high-priority `block` edge that overrides all other connection types.
