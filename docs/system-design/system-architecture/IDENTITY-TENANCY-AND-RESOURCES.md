-----
# System Design Specification: Identity, Tenancy & Resources

## 1. Architectural Overview

The system utilizes a **User-Centric Multi-Tenant Architecture**.

Unlike traditional SaaS models that treat the User as a subordinate resource within a Company, this architecture decouples **Sovereign Identity** (The User) from **Contextual Engagement** (The Tenant).

The core architectural philosophy is:

* **The User (Identity):** The atomic, persistent unit of the system. Users exist independently of any organization.
* **The Tenant (Context):** The environment where collaboration occurs.
    * **Sovereign Tenant (UPT):** The User’s private, permanent home for drafting and personal asset management.
    * **Contextual Tenant:** Shared spaces (Companies, Clubs, Projects) that lease the User's attention and enforce specific business rules.
* **The Resources (Value):** The functional components that drive the platform.
    * **Assets (Nouns):** Persistent state containers (Spaces, Tools, Documents, Outcomes).
    * **Services (Verbs):** The catalog of defined capabilities and workflows.
    * **Events (Time):** The transactional instance where a **User** executes a **Service** using **Assets** within a **Tenant**.

### 1.1 The Operational Model
The system operates on a "Hub and Spoke" principle:
1.  **Identity Sovereignty:** Users maintain a persistent identity and personal data repository (UPT).
2.  **Contextual Execution:** Users "visit" external Tenants to perform work.
3.  **Data Mobility:** Assets (like drafts or certificates) can be securely transferred between the Sovereign Scope (UPT) and Contextual Scope (Company) via specific "Publishing" or "Repatriation" workflows.

This architecture prioritizes User Agency while enforcing strict Data Integrity for the Organizations they serve.
-----

## 2. The User Entity

Before defining where data lives or how business is conducted, we must define the actor within the system: **The User**.

In this architecture, the User is the **Atomic Unit of Identity**. They are the digital representation of a flesh-and-blood human being. The User exists independently of any Company, Club, or Project. They are not defined by *who they work for*, but by *who they are*.

### 2.1 The Sovereign Identity
The User record (`users` table) is a global construct. It sits above the Tenant layer.
* **Persistence:** A User record persists even if every Tenant they belong to is deleted.
* **Uniqueness:** The User is identified by a globally unique credential (typically Email + UUID).
* **The "Keyring" Analogy:** The User holds a "Keyring." Each key on that ring opens a door to a different Tenant (Company A, Club B). The User owns the *Keyring*; the Tenants own the *Rooms*.

### 2.2 User Creation Vectors
A User enters the platform ecosystem through one of two vectors:

1.  **Organic Registration (Self-Sign-Up):**
    * A visitor arrives at the platform marketing site and clicks "Get Started."
    * **Result:** A User record is created, and their personal **UPT** (User Private Tenant) is immediately provisioned.
2.  **Invitation (Passive Entry):**
    * An existing Tenant Administrator invites `new.person@example.com` to join their workspace.
    * **Result:** A "Shadow User" (or Pending User) record is created. When the individual clicks the invitation link, they "Claim" this identity, set a password, and the system retroactively provisions their UPT.

### 2.3 The Global Profile
The User owns a set of attributes that travel with them across every Tenant context. These are personal properties, not business data.

* **Identity Data:** Full Name, Display Name, Avatar/Profile Picture.
* **Security Credentials:** Password hash, MFA settings, Recovery email.
* **Platform Preferences:** UI Theme (Dark/Light), Default Language, Timezone, Notification defaults.
* **Wallet/Billing:** Personal payment methods (for their own UPT subscriptions or personal purchases).

*Architectural Rule:* A Tenant Administrator (e.g., a Company Boss) cannot change a User’s Global Password or Personal Avatar. They can only control the User's permissions *within* that specific Company Tenant.

### 2.4 User Agency & The Platform Layer
The User has a baseline level of agency at the **Platform Layer**, before they even enter a specific Tenant context.

* **Authentication:** The User proves identity to the Platform (Log In).
* **Tenant Discovery:** The User can view a "Lobby" or "Dashboard" listing all Tenants they have access to.
* **Session Management:** The User controls their active sessions (e.g., "Log out of all devices").
* **Identity Management:** The User manages their own data privacy and account deletion (The Right to be Forgotten).

### 2.5 The User as the "Actor"
Once the User selects a context (enters a Tenant), they become the **Actor**.
* The User *initiates* events.
* The User *creates* assets.
* The User *consumes* services.

While the Tenant provides the "Stage" (the database constraints, the permissions, the billing), the User provides the "Action." The platform logs strictly record *User X performed Action Y in Tenant Z*.

-----

## 3. The Tenant Architecture: Identity Sovereignty Model

This system implements a **User-Centric Multi-Tenant Architecture**. Unlike traditional SaaS models where a user acts merely as a subordinate resource within a Company, our architecture establishes the User (via their Private Tenant) as the sovereign entity. The User is the "Hub," and external Organizations are the "Spokes" they choose to interact with.

### 3.1 Core Philosophy: The "Sovereign vs. Contextual" Model
We distinguish between two fundamental categories of tenancy based on ownership and persistence:

1.  **The Sovereign Tenant (UPT):** The digital extension of the "Flesh and Blood" human. It is the primary, persistent home of the user’s identity, private data, and universal preferences.
2.  **The Contextual Tenant (External):** A "Legal Fiction" or shared environment (Company, Club, Project) that the user visits. Here, the user adopts a specific "Persona" or "Avatar" (e.g., Employee, Member, Consultant).

### 3.2 The User Private Tenant (UPT)
The UPT is not just a "default workspace"; it is the architectural anchor for the User's existence in the system.

* **Definition:** A unique, system-generated tenant automatically provisioned 1:1 for every registered User.
* **Architectural Role:**
    * **Identity Anchor:** The UPT holds the user's global profile, security credentials, and audit history.
    * **Staging Ground:** A private sandbox where users can create Assets (Drafts, Plans) before "publishing" or "moving" them to a Contextual Tenant.
    * **The "Unified View":** The UPT acts as an aggregator, capable of displaying a "Master Calendar" or "Unified Inbox" that overlays events from all Contextual Tenants the user belongs to.
* **Lifecycle:** Tied inextricably to the User. It exists as long as the User account exists. It cannot be "left" or "joined"—it *is* the User.

### 3.3 Contextual Tenant Typology

We categorize tenants by their legal structure and permanence. 
These are external entities that the User connects to. The User enters these tenants to perform specific duties or collaborative acts.

| Tenant Type | User's Persona (Avatar) | Architectural Behaviour |
| :--- | :--- | :--- |
| **User Private Tenant (UPT)** | A Unix-style personal workspace automatically created for every user (see Sovereign Tenant (UPT) above). | Personal notes, private drafts, sandbox testing. |
| **Company** | *Employee / Contractor* | **Strict Hierarchy:** Data is legally owned by the Company. The User's access is revocable. Requires strict audit logging and typically involves "Seat-based" billing paid by the Company. Commercial SaaS use, invoicing, VAT handling. |
| **Organisation** | *Official / Delegate* | **Compliance Focus:** Similar to Company, but logic focuses on Grants/Govt. mandates rather than commercial profit. |
| **Committee** | *Representative* | **Semi-Formal:** Lightweight governance. Users often rotate roles (e.g., "Chairperson" this year, "Member" next year). |
| **Club** | *Member* | **Subscription-Inverted:** The User often pays the Tenant (Dues) to maintain access. Focus on Event participation and community resource sharing. |
| **Forum/Group** | *Participant* | **Digital-Only:** Loose coupling. Low security barriers. Focus on content exchange rather than asset management. |
| **Household** | *Family Member* | **Communal:** High trust, low security barriers. Resources are often "Common Goods" shared implicitly among all members. |
| **Project / Joint Venture** | *Collaborator* | **Transient Lifecycle:** A temporary intersection of users from different tenant entities, or for closed tenant entities, having a defined end-date. Upon conclusion, the active tenant dissolves, triggering a **Disposition Policy**: data (events, history, content) is either permanently purged or preserved in a **Read-Only Archive** (Project Library) for historical reference. |

The Tenant is not merely a database record; it is a complex object composed of several distinct data facets.

| Facet | Attributes | Architectural Purpose |
| :--- | :--- | :--- |
| **Identity** | `UUID`, `Slug`, `DisplayName`, `Type` | Unique identification and URL routing (e.g., `acme.app.com` or `/app/acme`). |
| **Legal & Finance** | `TaxID`, `LegalName`, `BillingAddress`, `Currency` | Connects the SaaS platform to the payment processor (e.g., Stripe Customer ID). Determines tax logic (VAT vs. Sales Tax). |
| **Configuration** | `ModulesEnabled`, `FeatureFlags`, `Preferences` | JSONB blob defining what this tenant *can* do. (e.g., A "Club" enables *Membership* modules; a "Company" enables *Invoicing*). |
| **Branding** | `LogoURL`, `PrimaryColor`, `CustomDomain` | Allows for "White Labeling" of the UI for this specific tenant context. |
| **Security Policy** | `SSOProvider`, `PasswordPolicy`, `MFA_Requirement` | Enforces authentication standards for all users entering this tenant. |

### 3.4 Tenant Typology & Behavioral Polymorphism
While all tenants share the base model above, their **Type** dictates their behaviour, default configuration, and available system modules. We treat this as **Behavioral Polymorphism**—the system adapts based on the tenant type.

#### A. User Private Tenant (UPT)
* **Definition:** A strictly private, system-generated sandbox for every individual user.
* **Behaviour:**
    * **Single-Player Mode:** No other users can be invited (by default).
    * **Zero-Config:** Pre-provisioned instantly upon user registration.
    * **Billing:** Usually free/freemium; no complex tax setup required.
    * **Use Case:** Personal notes, drafting content before moving to a shared tenant, testing.

#### B. Commercial Entity (Company / Organisation)
* **Definition:** A formal legal structure engaging in commerce or official duties.
* **Behaviour:**
    * **Hierarchical RBAC:** Requires deep permission trees (Departments, Managers).
    * **Audit Compliance:** Mandatory logging of all modifications for legal traceability.
    * **Financials:** Active connection to invoicing modules.
    * **Difference:** *Organisations* (NGOs/Govt.) may disable "Sales" modules but enable "Grant Management" or "Compliance" modules.

#### C. Community Entity (Club / Committee / Forum)
* **Definition:** A collective based on shared interest or democratic governance.
* **Behaviour:**
    * **Membership Management:** Focus shifts from "Employees" to "Members" (who may pay dues).
    * **Public Facing:** often requires a public CMS/Portal page (e.g., "Join our Sailing Club").
    * **Elections/Voting:** specialized modules for decision making.
    * **Billing:** Inverted billing (The tenant collects money from members, rather than just paying the SaaS platform).

#### D. Domestic Entity (Household)
* **Definition:** A familial unit.
* **Behaviour:**
    * **Shared Payment:** "Family Organizer" pays; others consume.
    * **Content Filtering:** Parent/Guardian controls over visible resources.
    * **Simplified UI:** Hides complex business features (Tax ID, Ledgers) in favor of usability.

#### E. Ephemeral Entity (Project / Joint Venture / Task Force)
* **Definition:** A time-bound tenant bridging users from *other* tenants.
* **Behaviour:**
    * **TTL (Time To Live):** The tenant is scheduled for "Archival" or "Deletion" after a specific date.
    * **Guest-First Architecture:** Users are rarely "created" here; they are "invited" from their primary Company tenants.
    * **Resource Borrowing:** May have permissions to view assets from a parent Company tenant.

### 3.5 Isolation Strategy
To ensure security in a multi-tenant environment, the architecture enforces isolation at two levels:

1.  **Logical Isolation (Row-Level):**
    * Every table (Assets, Services, Events) includes a `tenant_id` column.
    * Database policies (e.g., PostgreSQL (Row Level Security (RLS)) enforce `WHERE tenant_id = current_setting('app.current_tenant')` automatically.
2.  **Service Isolation (Nuxt Context):**
    * The Nuxt server middleware intercepts every request.
    * It resolves the Tenant (via Subdomain or Header).
    * It injects the `tenant_id` into the global request context/Pinia store before any page logic runs.
    * *Result:* A developer cannot accidentally query data from Tenant B while inside Tenant A, because the context filter is applied upstream.

### 3.6 The Connection Model (Membership)
The relationship between the **Sovereign UPT** and a **Contextual Tenant** is defined by a **Link Contract**.

* **The Contract:** Defines the *terms* under which the Sovereign User agrees to operate within the Contextual Tenant.
* **The "Persona":** When a user switches context to a "Company," the system suppresses their UPT capabilities and applies the Contract's constraints (e.g., "You cannot delete Assets here," "Your activity is being logged").
* **Data Portability:** This architecture supports specific workflows where a User can "Check Out" an Asset from a Company to their UPT (to work offline/privately) and "Check In" the result later, assuming the Contract permits it.

This is a pivotal refinement. You are distinguishing between **Owning the Container** (The Tenant itself) and **Owning the Content** (The Data inside). You are also introducing a critical distinction between **Closed Environments** (Work-for-Hire/Corporate) and **Open Environments** (Social/Discursive).

Here is the reworked text for Chapter 2, specifically sections 2.5 through 2.7, to codify these rules.

### 3.7 Tenant Sovereignty (Owning the House)
This section deals with the ownership of the *Tenant entity itself*, distinct from the data inside it.

### 3.7.1 The Primary Owner (The Root Admin)
Every Tenant (except the UPT) must have at least one **Primary Owner**. This is a specific UPT that holds the "Keys to the Castle."
* **Role:** The Primary Owner is responsible for the Tenant's legal standing, billing, and ultimate existence.
* **Founder Rights:** When a User creates a Company or Club, they are automatically the Primary Owner. This grants them the right to destroy the Tenant or transfer it.

### 3.7.2 Transfer of Tenant Sovereignty (Succession)
Tenant ownership is a tradable asset. A User can transfer the *entire* Tenant (Company, Club) to another User's UPT.
* **Scenario:** A Founder sells their business.
* **Mechanism:**
    1.  **Offer:** Current Owner initiates a "Transfer Ownership" request to a target UPT.
    2.  **Acceptance:** The target UPT must explicitly accept. (You cannot force ownership of a liability onto someone).
    3.  **The Switch:** Upon acceptance, the system reassigns the `owner_upt_id` of the Tenant record.
    4.  **Implication:** The new Owner now "owns" all data, assets, and history contained within that Tenant. The previous Owner is downgraded to a regular Member (or removed entirely).

## 3.8 Data Sovereignty: The "Open vs. Closed" Doctrine
This section determines who owns the *content* (Assets, Events, Posts) based on the nature of the Tenant. We categorize all Tenant Types as either **Open** or **Closed** environments.

### 3.8.1 Closed Tenants (The "Work for Hire" Doctrine)
**Applies to:** *Company, Organisation, Committee, Project.*

In these environments, the Tenant is the supreme authority. The User is acting as an agent of the Tenant.

* **Rule of Immediate Surrender:** The moment a User creates *any* data (Asset, Event, Document) within a Closed Tenant context, ownership rights vest immediately in the Tenant.
* **State Irrelevance:** This applies regardless of the state of the data (Draft, Private, Published).
    * *Example:* A User drafts a "Budget Proposal" in a Company Tenant but does not publish it. The Company Admin *can still see and seize* this draft. The User has no expectation of privacy from the Tenant Owner.
* **Deletion Rights:** A User may only delete content if their specific Role permits it. They cannot claim "Moral Rights" to delete their work if they leave the organization.

### 3.8.2 Open Tenants (The "Platform" Doctrine)
**Applies to:** *Forum/Group, Club (Social context).*

In these environments, the Tenant provides a stage, but the User (UPT) is the performer. The goal is discourse and interaction, which requires User agency.

* **Rule of UPT Priority:** The User (UPT) retains **Management Priority** over the content they generate, even though it resides in the Tenant's database.
* **Revocability:** The User creates the content, and the Tenant is granted a *license* to display it.
    * *Example:* A User posts a comment in a Public Forum Tenant. The Tenant displays it. However, the User retains the right to "Delete" or "Edit" that comment later. The Tenant Admin cannot prevent the user from removing their own contribution (though they may retain a hidden audit log for moderation).
* **Moderation Override:** The Tenant Owner retains a "Veto" right. They cannot *edit* a user's words (changing meaning), but they can *hide* or *remove* the content if it violates Tenant rules.

## 3.9 Deletion & Legacy Management
This section handles the complex scenarios of users leaving, accounts being deleted, or entire tenants being dissolved.

### 3.9.1 The "Orphan" Protocol (User Deletion in Open vs. Closed)
When a User deletes their UPT (Platform Account), the fate of their contributions depends on the Tenant Type.

* **In Closed Tenants:**
    * **Data Fate:** The data remains. It is vital business history.
    * **Attribution:** The system "Soft Unlinks" the record. The `created_by` field preserves the historical name (as a string) or points to a "Former Employee" placeholder. The actual UPT link is severed.
* **In Open Tenants:**
    * **Data Fate:** The User is presented with a choice during deletion: "Anonymize my contributions" OR "Nuke my contributions."
    * **The "Nuke" Option:** If chosen, the system performs a cascading delete of their posts.
    * **The "Thread Protection" Clause:** If deleting a post would destroy a collaborative thread (e.g., the first post in a lively debate), the system forces **Anonymization** instead of Deletion to protect the integrity of other users' replies.

### 3.9.2 Tenant Dissolution (The Captain Goes Down with the Ship)
If a Primary Owner deletes a Tenant (or it is tombstoned for non-payment):

* **The Wipe:** All data *owned* by that Tenant (under the definitions in 2.6) is scheduled for deletion.
* **The Repatriation Opportunity:**
    * Before the final wipe, the system *may* offer Users a "Lifeboat" feature.
    * Users can download a copy of their specific contributions (e.g., "Download my Forum Posts" or "Download my Project Files") to their personal UPT.
    * *Note:* This does not apply to "Company Secrets" in Closed Tenants, which die with the Tenant.

### Summary of Rules Table

| Action | Closed Tenant (Company) | Open Tenant (Forum) |
| :--- | :--- | :--- |
| **Draft Creation** | Owned by Tenant immediately. | Owned by User (UPT). |
| **Publishing** | Owned by Tenant. User is just "Author". | Shared ownership. User retains "Right to Delete". |
| **User Deletes Account** | Content stays. User anonymized. | User chooses: Anonymize or Delete (subject to Thread Protection). |
| **Admin Rights** | Admin can edit/seize User drafts. | Admin can hide posts, but should not edit content. |
| **Transfer** | Tenant ownership transfers via "Sale". | Tenant ownership transfers via "Moderation Handover". |

## 3.10 Billing & Liability
Because the UPT is the primary construct, we decouple **Usage** from **Payment**.

* **Liability Shield:**
    * **UPT Scope:** The User is solely liable for data in their UPT. A Company Admin has *zero* visibility or jurisdiction here.
    * **Context Scope:** The Contextual Tenant (Company) is liable for data within its boundaries.
* **Billing Cascade:**
    * The User may pay for "Pro features" in their UPT (Personal subscription).
    * The Company pays for "Enterprise features" in the Contextual Tenant.
    * *Crucially:* A Company can pay for a User's seat, but if the Company stops paying, the User **does not disappear**. They simply lose access to the Company Context, falling back to their persistent UPT.

## 3.11 Tenant Lifecycle & State Machine
While the Sovereign UPT is persistent, Contextual Tenants follow a strict lifecycle managed by their owners.

1.  **Provisioning:** Initiated by a User (via their UPT). Resources are allocated, financial identities (e.g., Stripe Customer) are created, and the initiating User becomes the first "Owner."
2.  **Active:** Fully operational. The Tenant is open for business; "Links" to other Users can be created, and Assets/Events can be fully managed.
3.  **Suspended:** Read-only access (usually due to failed payment or policy violation). Users can view existing data but cannot create new Assets.
4.  **Archived:** Data moved to "Cold Storage" (cheaper, slower access) for long-term retention. Common for finished Projects or dormant Committees.
    * *Architectural Nuance:* Prior to final archival, Users may be granted a grace period to "reclaim" or "check out" specific allowed assets back to their UPT.
5.  **Tombstoned:** Scheduled for permanent deletion (Hard Delete) after a grace period. The Contextual Tenant's data is purged, but the Users (and their UPTs) remain untouched.

-----

Yes, I did combine them in the previous iteration to show the relationship, but you are absolutely right—architecurally, it is cleaner to keep the **State Definitions** (Assets) separate from the **Execution Definitions** (Services & Events).

Separating them reinforces the database schema: Chapter 4 describes the `assets` table, while Chapter 5 describes the `services` and `events` tables.

Here are the two chapters separated and refined for your specification document.

---

## 4. The Resource Model (Assets)

Assets are the persistent "Nouns" of the platform. They are state containers that exist independently of time. Whether a meeting happens today or next year, the "Room" (Asset) and the "Agenda" (Asset) exist as tangible records in the database.

### 4.1 Asset Definition & Ownership
An Asset is a resource owned by a Tenant. While Users *interact* with Assets, the **Ownership** is strictly defined by the context in which the Asset was created (as per Section 2.6).

* **Contextual Creation:** Assets created within a Company/Club Tenant belong to that Tenant immediately.
* **Sovereign Creation:** Assets created within a User Private Tenant (UPT) belong to the User, until explicitly "Published" or "Transferred" to another Tenant.

### 4.2 Asset Classification (Polymorphism)
We utilize a polymorphic structure where all Assets share a core identity but function differently based on type.

#### 4.2.1 Spatial Assets (Locations)
These define the "Where". They are resources that can be locked to prevent double-booking.
* **Physical:** Warehouse, Factory, Concert Hall, Sports Pitch.
* **Virtual:** Zoom Room, Digital Channel, Department "Bucket".
* **Hybrid:** An Office that exists as a physical address but also a virtual grouping for staff.

#### 4.2.2 Informational Assets (Content)
These are documents or intellectual property. They often serve as **Inputs** (Agendas) or **Outputs** (Minutes) for events.
* **Examples:** Design Blueprints, Agendas, Minutes, Code Repositories, Patient Records.
* **Lifecycle:** These assets frequently move from *Draft* (Private/UPT) to *Published* (Shared Tenant).

#### 4.2.3 Object Assets (Equipment)
These are tools or items used *during* an activity.
* **Examples:** Vehicles (Fleet), Projectors, Medical Devices, Musical Instruments.
* **Inventory Logic:** These assets have status flags (Available, In-Use, Maintenance) that constrain their availability for Events.

### 4.3 Asset Hierarchy
Assets support self-referencing hierarchy to model complex real-world structures.
* *Example:* **Building A** (Parent) → **Floor 2** (Child) → **Room 204** (Grandchild).
* *Permissions:* Access granted to a Parent Asset typically cascades down to Child Assets unless explicitly overridden.

---

## 5. The Service & Event Model

This section covers the "Verbs" and "Time". It defines how the Tenant's capabilities (Services) are executed by Users (Events).

### 5.1 Services (The Blueprint)
Services represent the **Catalog of Capabilities**. They are the templates that define valid activities within a Tenant. A Tenant cannot host an Event unless a corresponding Service is defined.

* **Purpose:** To standardize data entry, billing, and resource requirements.
* **Attributes:**
    * **Name:** "Annual General Meeting", "Piano Lesson", "Forklift Maintenance".
    * **Default Duration:** e.g., 90 minutes.
    * **Required Resources:** Defines what *kind* of Assets are needed (e.g., "Requires 1x Spatial Asset" or "Requires 1x Object Asset").
    * **Required Artifacts:** Defines what documentation is needed (e.g., "Must have Agenda attached").

### 5.2 Events (The Instance)
The Event is the **Atomic Unit of Work**. It is the execution of a Service at a specific point in time.

#### 5.2.1 The Event Formula
$$Event = Service + Actor + Context + [Assets] + Time$$

* **Service:** The template being used (e.g., "Lecture").
* **Actor:** The User initiating or leading the event (e.g., "Professor").
* **Context:** The Tenant hosting the event (e.g., "University Dept").
* **Assets:** The specific resources booked (e.g., "Room 101" + "Projector").
* **Time:** The specific start/end timestamps.

#### 5.2.2 Input & Output Logic (The Workflow)
Events act as the "Binder" for Informational Assets, creating a complete historical record.

* **Input Assets (Prerequisites):**
    * Documents required *before* the event starts.
    * *Example:* An **Agenda** attached to a "Committee Meeting" Event.
    * *Constraint:* The Event cannot be marked "Complete" until required inputs are present.
	
* **Output Assets (Deliverables):**
    * Documents generated *during* or *after* the event.
    * *Example:* **Minutes** or a **Recording** generated from a "Committee Meeting".
    * *Ownership:* Output assets are automatically owned by the Tenant hosting the Event.

#### 5.2.3 Complex Event Scenarios

**The Lecture Event**
    * *Service:* "Teaching Session".
    * *Spatial Asset:* "Lecture Hall A".
    * *Input Asset:* "Slide Deck".
    * *Output Asset:* "Attendance Log".

Here is the fully consolidated architectural definition of the **Lecture Event**, combining the operational mechanics (Inputs/Outputs) with the pedagogical value (Educational Outcomes).

In our system, a Lecture is not merely a block of time on a calendar; it is a transactional Event that binds **Pedagogical Intent** (Inputs) with **Educational Outcomes** (Outputs).

**1. Input Assets (The Plan)**
These are the resources required *before* the Professor enters the room. They define the scope and content of the session.
* **Informational Assets (Content):**
    * *Slide Deck / Course Notes:* The primary presentation material.
        * *Origin:* Often drafted in the Professor's UPT, then "Published" to the University Tenant for this specific event.
    * *Reading List:* Reference materials distributed to students.
* **Internal Assets (Strategy):**
    * *Lesson Plan:* A document for faculty eyes only, outlining learning objectives and timing.

**2. Passive Output Assets (The Record)**
These are artifacts generated automatically or administratively *during* the event. They serve as the audit trail of the session.
* **Media Assets:**
    * *Lecture Capture:* An automated video/audio recording of the session.
    * *Whiteboard Snapshots:* Images captured during the class.
* **Administrative Assets:**
    * *Attendance Register:* A data object listing every Student User who "Checked In."
    * *Q&A Log:* A transcript of digital questions asked during the session.

**3. Educational Outcome Assets (The Value)**
This is the most critical category. These are **Interactive Output Assets** representing the intellectual exchange between Student and Institution. Unlike passive records, these require specific User actions.

* **A. Proof of Learning (Student Output):**
    * *Asset Type:* Response Asset.
    * *Examples:* "Post-Lecture Quiz Submission" or "Reflection Essay".
    * *Workflow:* The Event requires a mandatory "Exit Ticket" (Input). The Student generates the Response (Output).
    * *Ownership:* The Student retains the intellectual property of their essay, but the University owns the *Record* of the submission.

* **B. Verification & Accreditation (Institution Output):**
    * *Asset Type:* Assessment Asset.
    * *Examples:* "Grade (B+)" or "Competency Badge (Lab Safety Lvl 1)".
    * *Workflow:* The Professor validates the "Proof of Learning" and generates this Asset.
    * *Portability:* Uniquely, this Asset is designed to be **copied back** to the Student's UPT. The Student can then display this "Badge" in their personal profile to future employers (Company Tenants).

**Summary: The "Binder" Effect**
The Lecture Event acts as the permanent digital container that links the Plan, the Execution, and the Result.

| Event Phase | Asset Category | Specific Example | Ownership |
| :--- | :--- | :--- | :--- |
| **Preparation** | **Input (Content)** | "Thermodynamics Slides.pdf" | University (Transferred from Prof UPT) |
| **Execution** | **Output (Passive)** | "Lecture_Capture_Video.mp4" | University (Facility) |
| **Interaction** | **Output (Proof)** | "Student_Quiz_Answers.json" | Student (Licensed to Uni) |
| **Assessment** | **Output (Outcome)** | "Competency_Badge_Thermodynamics" | University (Copyable to Student UPT) |

**The Concert:**
    * *Service:* "Live Performance".
    * *Spatial Asset:* "Main Stage".
    * *Object Assets:* "Piano", "Microphones" (Reserved from Inventory).
    * *Input Asset:* "Set List" (Submitted by Band).

In the context of our architecture, the **Output Asset** represents the *record* or *artifact* generated by the event. For a **Concert**, the Output Assets would typically fall into two categories: **Media Artifacts** and **Administrative Records**.

Here are the specific examples of what the system would generate or attach as an Output Asset for a Concert:

**1. Media Artifacts (The Performance)**
* **Live Recording (Audio/Video):** A digital file (MP3/MP4) of the performance.
    * *Architectural Logic:* This asset is created *during* the event. Once the event ends, the file is saved to the Tenant’s storage and linked to the Event record.
    * *Ownership:* By default, the Tenant (the Venue/Club) owns this recording as the host of the event, unless a specific Service definition (contract) assigns it to the Artist's UPT.

**2. Administrative Records (The Business)**
* **Box Office Settlement Report:** A PDF or Data Object detailing tickets sold, revenue generated, and the split between the Venue and the Artist.
* **Incident/Security Log:** A report generated by security staff detailing any issues (elections, medical incidents) that occurred during the specific time window of the event.

**The "Binder" Effect**
Just as the **Lecture** binds the *Slides* (Input) to the *Attendance Log* (Output), the **Concert Event** acts as the permanent digital binder that connects:
* **Input:** The Set List (What they planned to play).
* **Output:** The Live Recording (What they actually played) + Settlement Report (What they earned).

-----

Here is the editorially refined and architecturally aligned version of **Chapter 6** and **Chapter 7**.

**Key Changes & Corrections:**

1.  **Numbering Fixes:** Corrected the section numbering in Chapter 7 (which jumped back to 6.4).
2.  **Relationship Logic Update (6.1):** Updated the "Asset ↔ Event" relationship from *One-to-Many* to *Many-to-Many*. This is critical to support the "Binder" architecture (Lecture = Room + Slides + Recording) established in previous chapters.
3.  **Interface Upgrades (6.2):**
      * Added `status` to the `Asset` interface (essential for the Draft/Published workflow).
      * Expanded the `Event` interface to distinguish between the "Location" (`spatial_asset_id`) and the "Binder Contents" (`linked_assets`).
      * Added `created_by_user_id` to track the "Author" vs "Owner" distinction.
4.  **Typo & Clarity Polish:** Standardized terminology (e.g., "Spatial Asset" vs "Where").

-----

## 6\. Data Model & Relationships

The following describes the logical relationships and schema definitions governing the system entities.

### 6.1 Entity Relationship Logic

1.  **User ↔ Tenant:** Many-to-Many.
      * *A User acts as a member of multiple Contextual Tenants (e.g., Employee of Company A, Member of Club B) while retaining ownership of their Sovereign UPT.*
2.  **Tenant ↔ Asset:** One-to-Many.
      * *An Asset belongs to exactly one Tenant at any specific point in time (though ownership can be transferred).*
3.  **Tenant ↔ Service:** One-to-Many.
      * *Services are capability definitions rooted in a specific Tenant's catalog.*
4.  **Service ↔ Event:** One-to-Many.
      * *A single Service definition (e.g., "Maths Class") spawns multiple Event instances (e.g., "Monday Class", "Tuesday Class").*
5.  **Event ↔ Asset:** Many-to-Many (The "Binder" Relationship).
      * *An Event occurs at a specific **Spatial Asset** (Location) but may also be linked to multiple **Informational Assets** (Inputs like Agendas; Outputs like Recordings).*

### 6.2 TypeScript Interfaces (Nuxt 4 Domain)

These interfaces represent the shape of data flowing through the Nuxt application and enforce the User-Centric architectural constraints.

```typescript
// 1. Identity & Context
type TenantType = 'UPT' | 'COMPANY' | 'ORG' | 'CLUB' | 'HOUSEHOLD' | 'PROJECT';

interface Tenant {
  id: string;
  name: string;
  type: TenantType;
  owner_user_id?: string; // If UPT, this links to the Sovereign User
  billing_status: 'active' | 'past_due' | 'suspended';
}

interface User {
  id: string;
  email: string;
  global_profile: UserProfile;
  // The ID of their sovereign workspace
  upt_tenant_id: string; 
}

// 2. The Link (Membership)
interface TenantMember {
  user_id: string;
  tenant_id: string;
  role: 'OWNER' | 'ADMIN' | 'MEMBER' | 'GUEST';
  joined_at: Date;
}

// 3. Resources (The "Nouns")
interface Asset {
  id: string;
  tenant_id: string; // Current Legal Owner
  created_by_user_id: string; // Original Author (for attribution)
  
  parent_asset_id?: string | null; // For nesting (e.g., Room inside Building)
  name: string;
  
  // Polymorphic Discriminators
  type: 'PHYSICAL' | 'VIRTUAL' | 'INFORMATIONAL';
  category: 'WAREHOUSE' | 'OFFICE' | 'DOCUMENT' | 'CERTIFICATE';
  
  // Workflow State
  status: 'DRAFT' | 'PUBLISHED' | 'ARCHIVED';
  
  meta: Record<string, any>; // Flexible fields specific to type
}

// 4. Services (The "Verbs" - Catalog)
interface ServiceDefinition {
  id: string;
  tenant_id: string;
  name: string; 
  default_duration_min: number;
  
  // Validation Rules
  required_asset_types?: string[]; // e.g., ['ROOM', 'PROJECTOR']
  required_input_docs?: string[]; // e.g., ['AGENDA']
}

// 5. Events (The "Time" - Instance)
interface Event {
  id: string;
  tenant_id: string; // The Host Context
  
  // The Definition
  service_id: string; 
  
  // The Context (Spatial)
  spatial_asset_id?: string; // Where is it happening? (Exclusive Lock)
  
  // The Binder (Inputs/Outputs)
  linked_assets: Array<{
    asset_id: string;
    relationship: 'INPUT' | 'OUTPUT' | 'RESOURCE';
  }>;
  
  primary_user_id: string; // The Actor/Host
  
  // The Timeline
  start_at: Date;
  end_at: Date;
  status: 'SCHEDULED' | 'IN_PROGRESS' | 'COMPLETED' | 'CANCELLED';
}
```

-----

## 7\. Security & Permission Strategy (Hybrid RBAC/ABAC)

We will implement a **Hybrid Access Control Model**. This combines the structural simplicity of **RBAC** (Role-Based Access Control) for high-level visibility with the contextual precision of **ABAC** (Attribute-Based Access Control) for specific actions.

### 7.1 The Core Philosophy

  * **RBAC is the Gatekeeper (Coarse-Grained):** It determines *if* a user can access a module, route, or general feature set.
      * *Example:* "Can I load the Invoices module?"
  * **ABAC is the Guard (Fine-Grained):** It determines *if* a user can perform a specific action on a specific resource instance based on real-time context.
      * *Example:* "Can I approve *this specific* invoice, given it is over $500 and I am a Junior Manager?"

### 7.2 Layer 1: RBAC (The Broad Scope)

Roles are assigned at the **Tenant Level**. They provide baseline permissions that apply across the entire tenant unless specifically restricted by deeper ABAC policies.

**Standard Roles:**

1.  **Owner:** Full structural control (Billing, Deleting Tenant, Transferring Ownership).
2.  **Admin:** Full operational control (Manage Users, Settings, Service Definitions).
3.  **Member:** Standard read/write access to non-sensitive resources (Creating Events, Viewing Assets).
4.  **Guest/Observer:** Read-only access to specifically shared resources.

*Implementation Note:* These roles map directly to Nuxt Route Middleware (e.g., protecting `/settings` routes).

### 7.3 Layer 2: ABAC (The Fine Scope)

Once RBAC grants access to the "Area," ABAC determines access to the "Item." Permissions are calculated dynamically at runtime by evaluating attributes of the **Subject** (User), **Resource** (Asset/Event), and **Environment** (Context).

#### A. The Attributes

To make a decision, the system evaluates three sets of attributes:

| Attribute Set | Examples |
| :--- | :--- |
| **Subject (User)** | `id`, `role`, `department`, `upt_id` |
| **Resource (Entity)** | `owner_id`, `status` (DRAFT/PUBLISHED), `created_by`, `sensitivity` |
| **Environment** | `current_time`, `request_origin`, `parent_tenant_type` |

#### B. The Policy Logic

Policies are conditional rules defined in the application logic.

  * **Example Policy 1 (The Author Rule):**
    > "Users can edit an Event **IF** `Event.primary_user_id == User.id`."
  * **Example Policy 2 (The Draft Rule):**
    > "Users can delete an Asset **IF** `Asset.status == 'DRAFT'`." (Once published to a Company, deletion rights may be revoked).
  * **Example Policy 3 (The Hierarchy Rule):**
    > "Users can view an Asset **IF** `User.department == Asset.department`."

### 7.4 Evaluation Flow

When a User attempts an action (e.g., `updateEvent(event_id)`), the system runs the following "Permission Pipeline":

1.  **Authentication Check:** Is the user logged in?
2.  **Tenant Context Check:** Does the user have a valid membership in the current Tenant?
3.  **RBAC Check (Static):**
      * *If Role == 'Owner':* **ALLOW** (Bypass ABAC, generally).
      * *If Role == 'Guest':* **DENY** (if action is Write).
4.  **ABAC Check (Dynamic):**
      * Fetch Resource Attributes (e.g., query the Event).
      * Run Policy Matchers:
          * `Constraint: is_author?` -\> False.
          * `Constraint: is_draft?` -\> True.
      * **Result:** **ALLOW** or **DENY**.

### 7.5 Implementation Specification (Nuxt 4 / CASL-style)

In the codebase, permissions should be defined as "Abilities" using a composable pattern.

```typescript
// Conceptual Interface for the Permission Engine

interface PermissionRequest {
  action: 'create' | 'read' | 'update' | 'delete' | 'publish';
  subject: 'Event' | 'Asset' | 'Service';
  resource?: any; // The actual object instance (for ABAC checks)
}

// Logic Flow (Pseudo-code)
function defineAbilities(user: User, context: Tenant) {
  const { can, cannot, build } = new AbilityBuilder();

  // 1. RBAC Baseline
  if (user.role === 'ADMIN') {
    can('manage', 'all'); 
  } else {
    can('read', 'all');
  }

  // 2. ABAC Refinements
  // "Members can only update events they created"
  can('update', 'Event', { primary_user_id: user.id });

  // "Members cannot delete Assets that are Published (even if they created them)"
  cannot('delete', 'Asset', { status: 'PUBLISHED' });

  return build();
}
```

### 7.6 Database Schema for Custom ABAC (Optional)

For advanced tenants requiring custom governance (e.g., "Only allow editing on Fridays"), dynamic rules can be stored:

  * **Table:** `permission_policies`
  * **Columns:**
      * `tenant_id`
      * `resource_type` (e.g., 'Event')
      * `action` (e.g., 'approve')
      * `conditions` (JSONB) - *Stores the attribute logic, e.g., `{"status": "pending", "amount_limit": 500}`*

### 7.7 Summary of Decision Matrix

| User Role | Action | Resource State | Decision | Reason |
| :--- | :--- | :--- | :--- | :--- |
| Member | Delete | Event (Draft) | **Allow** | Author + Draft Status |
| Member | Delete | Event (Published) | **Deny** | ABAC Policy: Cannot delete published history |
| Admin | Delete | Event (Published) | **Allow** | RBAC Override (Admin Privilege) |
| Guest | View | Event (Private) | **Deny** | ABAC Policy: Private flag set |

-----
