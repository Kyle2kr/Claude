# Module 6: SharePoint Administration

**Time to complete:** ~60 minutes  
**Video Reference:** [Microsoft 365 Admin Center Full Course – SharePoint & Teams Admin Tutorials](https://www.youtube.com/playlist?list=PLcvP4wxg_hmhb063LxUWk0Bm5vlsWtZc1)  
**Channel:** [@bearded365guy](https://www.youtube.com/@bearded365guy)  
**SharePoint Admin Center:** `https://[tenantname]-admin.sharepoint.com`

---

## Learning Objectives

By the end of this module you will be able to:

- Navigate the SharePoint Admin Center
- Understand the difference between site types
- Create and manage SharePoint sites
- Configure sharing and external access settings
- Manage site permissions
- Understand the relationship between Teams and SharePoint
- Handle storage quotas

---

## 6.1 What Is SharePoint in M365?

SharePoint is Microsoft 365's file storage, intranet, and document collaboration platform. In modern M365, it's deeply integrated:

- Every **Microsoft 365 Group** and **Team** automatically gets a SharePoint site
- **OneDrive for Business** is built on SharePoint (each user gets a personal SharePoint site)
- SharePoint is where Teams files are actually stored

Think of it as the back-end file system for the whole tenant.

---

## 6.2 Getting to the SharePoint Admin Center

- From admin.microsoft.com: **Admin centers → SharePoint**
- Direct URL: `https://[tenantname]-admin.sharepoint.com`
  - Replace `[tenantname]` with the tenant's `.onmicrosoft.com` prefix (e.g., `contoso-admin.sharepoint.com`)

### Admin Center Layout

| Left Nav Section | What it manages |
|-----------------|----------------|
| **Sites → Active sites** | All SharePoint sites in the tenant |
| **Sites → Deleted sites** | Recently deleted sites (recoverable for 93 days) |
| **Policies → Sharing** | Org-wide external sharing settings |
| **Policies → Access control** | Unmanaged device restrictions |
| **Settings** | Org-wide SharePoint settings |
| **Migration** | SharePoint Migration Tool settings |
| **Advanced → More features** | Legacy admin features |

---

## 6.3 Site Types

| Type | Created by | Backed by | Use case |
|------|-----------|-----------|----------|
| **Team site** | Admin or M365 Group creation | M365 Group | Collaboration within a team/department |
| **Communication site** | Admin or users | No M365 Group | Company intranet, news, announcements |
| **OneDrive** | Auto-created per user | Personal | Individual file storage |
| **Teams-connected site** | Auto-created with each Team | M365 Group (same as Team) | Files tab in Teams channels |

---

## 6.4 Viewing All Sites

1. In the SharePoint Admin Center, go to **Sites → Active sites**
2. You'll see a table with:
   - Site name and URL
   - Template type (Team site, Communication site, etc.)
   - Storage used / allocated
   - Primary admin
   - Last activity date

This is your master list of all SharePoint sites in the tenant.

---

## 6.5 Creating a New SharePoint Site

### When to Create a Team Site vs. Communication Site

- **Team site:** For a group of people who collaborate together (e.g., the Finance department, a project team)
- **Communication site:** For broadcasting information to a wide audience (e.g., the company intranet, HR policies portal)

### Creating a Team Site

1. In **Sites → Active sites**, click **+ Create**
2. Choose **Team site**
3. Fill in:
   - **Site name** (becomes the URL — choose carefully, it's not easy to change)
   - **Site description**
   - **Privacy settings:** Private (members only) or Public (anyone in org can access)
   - **Primary owner**
4. Click **Finish**

SharePoint creates the site and an associated M365 Group automatically.

### Creating a Communication Site

1. In **Sites → Active sites**, click **+ Create**
2. Choose **Communication site**
3. Choose a design template (Blank, Showcase, Topic)
4. Fill in site name, description, owner
5. Click **Finish**

---

## 6.6 Site Permissions

SharePoint uses permission groups to control access. Every Team/Group site has three default groups:

| Default Group | Access Level |
|---------------|-------------|
| **Owners** | Full Control — can manage settings, add members, delete content |
| **Members** | Edit — can add/edit/delete files and pages |
| **Visitors** | Read — can view content only |

### Managing Permissions

1. Go to the site in the SharePoint Admin Center (click the site name)
2. Click **Permissions** in the details panel
3. Click **Manage additional admins** to add site collection administrators
4. To manage members/owners: Go to the actual SharePoint site → click **Settings (gear) → Site permissions**

> **Teams-connected sites:** Membership is managed through the Team in Teams, not directly in SharePoint. Adding/removing someone from the Team automatically adjusts their SharePoint access.

### Sharing with Specific People

To give a single external or internal user access without making them a group member:

1. Navigate to the site, the folder, or the file
2. Click **Share**
3. Enter the person's email, set the permission level
4. Click **Send**

---

## 6.7 External Sharing Settings

This is one of the most important governance decisions for every client. Controls whether and how content can be shared outside the organization.

### Org-Wide Sharing Level

1. In the SharePoint Admin Center, go to **Policies → Sharing**
2. The top slider controls the maximum sharing level for the whole tenant:

| Level | What it allows |
|-------|---------------|
| **Anyone** | Anyone with a link can access — no sign-in required (most permissive) |
| **New and existing guests** | External users must sign in or verify via email OTP |
| **Existing guests only** | Only people already in the tenant's guest list |
| **Only people in your organization** | No external sharing (most restrictive) |

> **MSP Recommendation:** Start clients at **New and existing guests** as a balanced default. Set to **Only people in your organization** for high-security clients (legal, healthcare, finance).

### Per-Site Sharing Override

You can restrict sharing more tightly for specific sites (but you can't make a site more permissive than the org-wide setting).

1. In **Sites → Active sites**, click the site
2. In the details panel, click **Sharing**
3. Set the site-level sharing to a more restrictive option

---

## 6.8 The Relationship Between Teams and SharePoint

This is critical to understand to avoid confusion when clients ask about file storage.

```
Microsoft Team
    └── General channel         → Files stored in: SharePoint site / Shared Documents / General
    └── Project Alpha channel   → Files stored in: SharePoint site / Shared Documents / Project Alpha
    └── HR (Private channel)    → Files stored in: SEPARATE SharePoint site (auto-created for private channels)
```

**Key points:**
- The Files tab in any Teams channel IS a view into a folder in the team's SharePoint document library
- Deleting a file in Teams deletes it in SharePoint and vice versa
- SharePoint site = full feature set; Teams Files tab = simplified view of the same content
- If a client needs advanced document management (metadata, workflows, versioning), use the SharePoint site directly

---

## 6.9 Storage Management

### Checking Storage

1. In **Sites → Active sites**, the **Storage** column shows usage per site
2. Go to **Settings → Site storage limits** to see the total tenant storage pool

### Allocating Storage to a Site

By default, M365 manages storage dynamically from a shared pool. To set a specific limit on a site:

1. Click the site in **Active sites**
2. Click **Storage** in the details panel
3. Toggle to **Manual** and set a specific GB limit

> **Typical allocation:** Business Basic = 1 TB per user pooled. Business Standard/Premium = 1 TB per user. So a 50-user tenant has roughly 50 TB pooled storage — more than enough for most SMBs.

---

## 6.10 Recovering Deleted Sites

Sites are soft-deleted and recoverable for **93 days**.

1. In the SharePoint Admin Center, go to **Sites → Deleted sites**
2. Select the site
3. Click **Restore**

---

## Knowledge Check

1. What type of SharePoint site is automatically created when someone creates a Microsoft Team?
2. A client wants to prevent any files from being shared with people outside the company. Where do you configure this?
3. A user accidentally deleted a SharePoint site last week. Can it be recovered? Where?
4. What is the difference between a Team site and a Communication site?
5. If a file is deleted from the Files tab in Teams, what happens to it in SharePoint?

---

[← Module 5: Microsoft Teams](./module-05-teams.md) | [Next: Module 7 – Security & Compliance Basics →](./module-07-security.md)
