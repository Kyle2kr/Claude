# Module 1: The Microsoft 365 Admin Center

**Time to complete:** ~45 minutes  
**Video Reference:** [New Microsoft 365 Admin? Start Here! – The Bearded 365 Guy](https://www.youtube.com/watch?v=_aoaeXvlX2Q)  
**Also watch:** [Microsoft 365 Admin Center Refresh Course – The Bearded 365 Guy](https://www.youtube.com/watch?v=spgDzQ6ITL4)

---

## Learning Objectives

By the end of this module you will be able to:

- Navigate the M365 Admin Center confidently
- Locate each major admin sub-portal
- Read and act on the Service Health dashboard
- Customize your admin experience

---

## 1.1 Logging In

1. Open a browser and go to [https://admin.microsoft.com](https://admin.microsoft.com)
2. Sign in with your Global Admin credentials
3. If prompted for MFA, complete the verification

> **MSP Note:** When managing client tenants, you'll sign in via your own GDAP (Granular Delegated Admin Privileges) account in Partner Center, then "Act as" the client. Never use a client's own Global Admin account for day-to-day work.

---

## 1.2 The Admin Center Layout

When you land on the home page you'll see three main areas:

```
┌─────────────────────────────────────────────────────┐
│  Top Bar: Search | Notifications | Settings | Help  │
├──────────────┬──────────────────────────────────────┤
│              │                                      │
│  Left Nav    │         Main Content Area            │
│  (collapsed  │         (Cards / Dashboard)          │
│  by default) │                                      │
└──────────────┴──────────────────────────────────────┘
```

### Left Navigation Panel

Click the hamburger menu (≡) to expand it. Key sections:

| Section | What it does |
|---------|-------------|
| **Home** | Dashboard cards — quick health overview |
| **Users** | Active Users, Guest Users, Contacts |
| **Groups** | Microsoft 365 Groups, Distribution Lists, Security Groups |
| **Roles** | Admin role assignments |
| **Resources** | Rooms, Equipment, Sites |
| **Billing** | Subscriptions, Licenses, Invoices |
| **Support** | Create service requests |
| **Settings** | Org settings, Domains, Security |
| **Setup** | Guided setup wizards |
| **Reports** | Usage analytics |
| **Health** | Service Health, Message Center |
| **Admin centers** | Exchange, Teams, SharePoint, etc. |

---

## 1.3 Dashboard Cards

The home page shows cards summarizing your tenant's health. You can:

- Add or remove cards via **+ Add card**
- Rearrange cards by dragging
- Click any card to drill in

Cards you should always have visible:
- **Service Health** — current Microsoft service outages
- **Message Center** — upcoming changes from Microsoft
- **User Management** — quick add/manage users
- **Active Users** — license counts

---

## 1.4 Service Health

This is your first stop when a client reports an issue (email down, Teams not working, etc.).

1. In the left nav, click **Health → Service Health**
2. You'll see a list of all Microsoft 365 services (Exchange, Teams, SharePoint, etc.)
3. A green checkmark = healthy; a warning triangle or red X = incident or advisory
4. Click any service to see the incident history and Microsoft's remediation updates

**Practice:** Find the current status of Exchange Online and write down whether it shows any active incidents.

---

## 1.5 Message Center

Microsoft posts change notifications here before they roll out — new features, deprecations, action required items.

1. Go to **Health → Message Center**
2. Filter by **Major updates** to see the most impactful items
3. Mark items as read or favorite as you action them

> **MSP Tip:** Check the Message Center at least weekly. Clients will call you when features change unexpectedly — you should know before they do.

---

## 1.6 The Admin Center Sub-Portals

Each Microsoft 365 workload has its own dedicated admin center. You'll get deeper access to settings than the main admin.microsoft.com provides.

Access them via **Admin centers** at the bottom of the left nav, or bookmark these directly:

| Admin Center | URL |
|---|---|
| Exchange | https://admin.exchange.microsoft.com |
| Teams | https://admin.teams.microsoft.com |
| SharePoint | https://[tenant]-admin.sharepoint.com |
| Security | https://security.microsoft.com |
| Compliance | https://compliance.microsoft.com |
| Entra ID (Azure AD) | https://entra.microsoft.com |
| Intune | https://intune.microsoft.com |

---

## 1.7 Search Bar

The search bar at the top of admin.microsoft.com is powerful:

- Type a user's name to jump straight to their profile
- Type a setting name (e.g., "MFA") to jump to that configuration page
- Type a task (e.g., "add user") for direct links

**Practice:** Use the search bar to find the "Domains" settings page without using the left nav.

---

## Knowledge Check

Before moving to Module 2, make sure you can answer:

1. Where do you check if Microsoft Exchange is currently experiencing an outage?
2. What is the difference between the main Admin Center and the Exchange Admin Center?
3. Where would you look to see upcoming Microsoft 365 feature changes?
4. What is the Message Center used for?

---

[← Back to Course Index](./index.md) | [Next: Module 2 – User Management →](./module-02-user-management.md)
