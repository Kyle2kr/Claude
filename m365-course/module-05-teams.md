# Module 5: Microsoft Teams Administration

**Time to complete:** ~60 minutes  
**Video Reference:** [New Microsoft 365 Admin? Start Here! – The Bearded 365 Guy](https://www.youtube.com/watch?v=_aoaeXvlX2Q)  
**Channel:** [@bearded365guy](https://www.youtube.com/@bearded365guy)  
**Teams Admin Center:** [https://admin.teams.microsoft.com](https://admin.teams.microsoft.com)

---

## Learning Objectives

By the end of this module you will be able to:

- Navigate the Teams Admin Center
- Create and manage Teams and channels
- Configure messaging, meeting, and calling policies
- Manage guest access and external access
- Manage Teams apps and permissions
- Assign phone numbers (calling overview)

---

## 5.1 The Teams Admin Center

### Getting There

- From admin.microsoft.com: **Admin centers → Teams**
- Direct URL: [https://admin.teams.microsoft.com](https://admin.teams.microsoft.com)

### Layout Overview

| Left Nav Section | What it manages |
|-----------------|----------------|
| **Dashboard** | Overview, service health for Teams |
| **Teams** | Manage all teams, create/delete teams |
| **Users** | Per-user Teams settings, policies assigned |
| **Meetings** | Meeting policies, conference bridges |
| **Voice** | Phone numbers, calling policies, dial plans |
| **Messaging policies** | Chat features (GIFs, memes, read receipts) |
| **Teams apps** | App permission policies, app setup policies |
| **Locations** | Emergency addresses, network topology |
| **Policy packages** | Bundled policy sets for user types |
| **Analytics & reports** | Usage reports |
| **Settings** | Org-wide Teams settings |

---

## 5.2 Teams vs. Channels — Key Concepts

| Concept | Description |
|---------|-------------|
| **Team** | A group of people who work together — has its own SharePoint site, mailbox, and channels |
| **Channel** | A topic-based conversation space within a team |
| **Standard channel** | Visible to all team members |
| **Private channel** | Visible only to invited members within the team |
| **Shared channel** | Shared with specific external users (without them needing to be guests) |

---

## 5.3 Managing Teams

### Viewing All Teams

1. In the Teams Admin Center, go to **Teams → Manage teams**
2. You'll see a list of all teams in the tenant with owner count, member count, status, and privacy setting

### Creating a New Team

**Option A: Via Teams Admin Center**
1. Go to **Teams → Manage teams**
2. Click **+ Add**
3. Fill in team name, description
4. Set privacy: **Private** (invite only) or **Public** (any tenant user can join)
5. Click **Apply**

**Option B: Via Teams Client (end-user flow — show clients this)**
1. In Teams, click **Teams** in the sidebar
2. Click **+ Join or create a team**
3. Click **Create a team**
4. Follow the prompts

> **Governance Tip:** For clients, we usually disable end-user team creation and require it to go through a request process. This prevents "team sprawl." Configure this under **Settings → Teams settings → Who can create teams**.

### Deleting a Team

1. In **Teams → Manage teams**, select the team's checkbox
2. Click **Delete**
3. Confirm deletion

Deleted teams are soft-deleted and recoverable for 30 days via the Microsoft 365 Admin Center or PowerShell.

---

## 5.4 Org-Wide Teams Settings

Go to **Settings** in the left nav of the Teams Admin Center.

Key settings to review with every new client:

| Setting | Recommended for most SMBs |
|---------|--------------------------|
| **External access** | On — allows communication with other Teams tenants |
| **Guest access** | On — allows external guests to be invited to teams |
| **Teams notifications and feeds** | On |
| **Email integration** | On (allows emailing a channel address) |
| **Files → SharePoint** | On |
| **Organization** | On (show org chart) |
| **Messaging** | Review per client preference |

---

## 5.5 Guest Access

Guest access lets external users (partners, clients, vendors) join a Team using their own Microsoft account or email.

### Enabling Guest Access

1. In the Teams Admin Center, go to **Settings**
2. Scroll to **Guest access**
3. Toggle **Allow guest access in Microsoft Teams** to **On**
4. Configure what guests can do:
   - Make private calls
   - Use IP video in meetings
   - Share screen
   - Edit sent messages

### Inviting a Guest to a Team

Guests are invited from within the Teams client by a Team owner:
1. In the team, click (**···**) next to the team name → **Add member**
2. Type the external email address
3. Teams sends an invitation email to the guest
4. The guest accepts and logs in via their own account or a one-time passcode

---

## 5.6 External Access (Federation)

External access (federation) is different from guest access:

| | External Access | Guest Access |
|---|---|---|
| **Who** | Users in other Microsoft 365 or Skype for Business tenants | Anyone with an email address |
| **Access** | Chat and calling only — they can't join your Teams channels | Full participation in a specific Team |
| **Experience** | Appears as external in chat | Appears as guest in the team |

External access is on by default for all Microsoft 365 tenants. You can restrict it to specific domains if needed:

1. In the Teams Admin Center, go to **Users → External access**
2. Configure allow/block lists for specific domains

---

## 5.7 Messaging Policies

Messaging policies control what users can do in chat and channels.

1. Go to **Messaging policies**
2. The **Global (Org-wide default)** policy applies to everyone unless you assign a different policy
3. Click the policy to edit settings:

| Setting | Notes |
|---------|-------|
| **Delete sent messages** | Off for compliance-focused clients |
| **Edit sent messages** | Usually On |
| **Read receipts** | User-controlled is a good default |
| **Chat** | Off for guest-only orgs |
| **Giphy/memes/stickers** | Client preference — off for more conservative clients |
| **Priority notifications** | On — useful for urgent alerts |

### Creating a Custom Policy

To give a specific group of users different settings:
1. Click **+ Add**
2. Name the policy, configure settings
3. Assign it to users under **Users** in the left nav

---

## 5.8 Meeting Policies

Meeting policies control what meeting participants can do.

1. Go to **Meetings → Meeting policies**
2. Key settings in the Global policy:

| Setting | Notes |
|---------|-------|
| **Allow cloud recording** | On for most; some clients want Off for compliance |
| **Allow transcription** | On — helpful feature |
| **Who can bypass the lobby** | "People in my org and guests" is a safe default |
| **Allow anonymous users to join** | Consider Off for security-focused clients |
| **Max meeting duration** | 30 hours (leave as default) |

---

## 5.9 Teams Phone (Calling Overview)

If a client uses Microsoft Teams as their phone system, you'll manage this under **Voice**.

### Voice Setup Options

| Option | Description |
|--------|-------------|
| **Microsoft Calling Plans** | Microsoft is the carrier — numbers assigned directly in M365 |
| **Direct Routing** | Client's existing SBC (Session Border Controller) connects Teams to a telco carrier |
| **Operator Connect** | A Microsoft-approved carrier (e.g., Telstra, BT) provisions numbers via a portal |

### Assigning a Phone Number (Calling Plans)

1. Ensure the user has a **Teams Phone** license assigned
2. In the Teams Admin Center, go to **Voice → Phone numbers**
3. Select an unassigned number
4. Click **Edit** and assign it to the user
5. Go to **Users** in the Teams Admin Center, click the user
6. Assign the **Calling policy** and **Dial plan** as needed

---

## 5.10 Teams Apps

Control which apps users can install in Teams.

1. Go to **Teams apps → Permission policies**
2. The Global policy controls what apps are available
3. You can:
   - Allow all apps
   - Block specific apps
   - Allow only Microsoft apps

> **Common MSP Use Case:** Block third-party apps entirely for high-compliance clients (finance, legal, healthcare).

---

## Knowledge Check

1. What is the difference between Guest Access and External Access in Teams?
2. Where do you go to prevent end users from creating their own Teams?
3. A client wants to prevent their staff from deleting sent messages. Which policy controls this?
4. A user needs to receive calls on their Teams app. What must be assigned before you can give them a phone number?
5. What happens to a deleted Team — is it gone immediately?

---

[← Module 4: Exchange Online](./module-04-exchange.md) | [Next: Module 6 – SharePoint →](./module-06-sharepoint.md)
