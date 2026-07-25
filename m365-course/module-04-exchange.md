# Module 4: Exchange Online Administration

**Time to complete:** ~75 minutes  
**Video Reference:** [How to Understand the Admin Portal as Administrator in Microsoft 365](https://www.youtube.com/watch?v=-6N3hInSHT0)  
**Channel:** [@bearded365guy](https://www.youtube.com/@bearded365guy)  
**Exchange Admin Center:** [https://admin.exchange.microsoft.com](https://admin.exchange.microsoft.com)

---

## Learning Objectives

By the end of this module you will be able to:

- Navigate the Exchange Admin Center (EAC)
- Manage user mailboxes and settings
- Create and manage shared mailboxes
- Set up distribution groups and mail-enabled security groups
- Configure basic mail flow rules
- Manage email aliases
- Set up Out-of-Office / Automatic Replies on behalf of a user

---

## 4.1 The Exchange Admin Center (EAC)

The EAC is the dedicated portal for all email configuration. Think of it as the "deep settings" for Exchange that aren't available in admin.microsoft.com.

### Getting There

- From admin.microsoft.com: **Admin centers → Exchange**
- Direct URL: [https://admin.exchange.microsoft.com](https://admin.exchange.microsoft.com)

### EAC Layout

| Left Nav Section | What it manages |
|-----------------|----------------|
| **Recipients** | Mailboxes, Groups, Resources, Contacts, Mail flow settings per user |
| **Mail flow** | Rules, Connectors, Accepted Domains, Remote domains |
| **Migration** | Mailbox migration batches |
| **Reports** | Mail flow reports, spam/malware summaries |
| **Insights** | Proactive mail flow insights |
| **Settings** | Org-wide email settings |
| **Public folders** | Legacy public folder management |

---

## 4.2 Managing User Mailboxes

### Viewing a Mailbox

1. In the EAC, go to **Recipients → Mailboxes**
2. Click a user's name to open their mailbox settings panel
3. Key tabs:

| Tab | What you can configure |
|-----|----------------------|
| **General** | Display name, email address, alias |
| **Mail flow settings** | Message size limits, delivery restrictions |
| **Mailbox delegation** | Full Access, Send As, Send on Behalf |
| **Email apps** | Enable/disable Outlook, IMAP, POP3, ActiveSync |
| **Manage mailbox archive** | Enable in-place archive |
| **Litigation hold** | Preserve all mailbox content for legal/compliance |

---

## 4.3 Email Aliases

An alias is an additional email address that delivers to the same mailbox. Useful when:
- An employee goes by a nickname (j.smith@ and john.smith@)
- A client rebrands and needs mail to the old domain to still arrive

### Adding an Alias

1. In EAC, go to **Recipients → Mailboxes**, click the user
2. Under **Email addresses**, click **Manage email address types**
3. Click **+ Add email address type**
4. Choose **SMTP** and enter the alias (e.g., `jsmith@contoso.com`)
5. Click **Save**

> The alias delivers to the mailbox, but the user's reply-to is still their primary address.

---

## 4.4 Shared Mailboxes

Shared mailboxes are a team inbox that multiple people can access — perfect for `info@`, `support@`, `accounts@`.

- No per-user license needed for up to 50 GB storage
- Users access it from their own Outlook via "Open another mailbox" or auto-mapped in their folder list

### Creating a Shared Mailbox

1. In EAC, go to **Recipients → Mailboxes**
2. Click **Add a shared mailbox**
3. Fill in:
   - **Display name** (e.g., `Support Team`)
   - **Email address** (e.g., `support@contoso.com`)
4. Click **Create**
5. After creation, click **Edit** on the new mailbox
6. Go to **Delegation** → **Read and manage (Full Access)**
7. Click **Edit** and add the users who need access
8. Optionally add **Send as** permissions so users can reply from the shared address

### Auto-Mapping

When you grant Full Access, Outlook automatically adds the shared mailbox to the user's mailbox list within 30–60 minutes. If a user needs it sooner, they can add it manually via **File → Add Account** in Outlook (enter just the email address).

---

## 4.5 Distribution Groups

A distribution group is an email address that sends to multiple recipients — like a mailing list.

- `allstaff@contoso.com` → sends to everyone
- `sales@contoso.com` → sends to the sales team

### Creating a Distribution Group

1. In EAC, go to **Recipients → Groups**
2. Click **+ Add a group**
3. Choose **Distribution** as the group type
4. Fill in:
   - **Name** and **description**
   - **Group email address**
5. Add **Owners** (who can manage membership)
6. Add **Members**
7. Set delivery settings:
   - **Require sender authentication** — uncheck if external people need to email the group

### Mail-Enabled Security Groups

Same as a distribution group but also usable for granting access to SharePoint, Teams, etc. Create these when the group needs dual purpose (email + permissions).

---

## 4.6 Resource Mailboxes (Rooms & Equipment)

Room and equipment mailboxes allow meeting rooms and shared resources (projectors, pool cars) to be booked directly from calendar invites.

### Creating a Room Mailbox

1. In EAC, go to **Recipients → Resources**
2. Click **Add a resource**
3. Choose **Room**
4. Fill in display name and email address (e.g., `confroom-a@contoso.com`)
5. Set capacity (number of people the room holds)
6. Under **Booking options** you can configure:
   - Auto-accept meetings
   - Maximum booking duration
   - Booking window (how far in advance)

---

## 4.7 Mailbox Delegation

Allow one user to access another user's mailbox or send emails on their behalf.

| Permission | What it allows |
|------------|---------------|
| **Full Access** | Open the mailbox, read/move/delete all email |
| **Send As** | Send email that appears to come FROM the other address (no "on behalf of" shown) |
| **Send on Behalf** | Send email showing "From: Sender on behalf of Mailbox Owner" |

### Setting Delegation in EAC

1. Go to **Recipients → Mailboxes**, click the mailbox
2. Click **Delegation**
3. Under the relevant permission type, click **Edit**
4. Add the user who needs the access
5. Click **Save**

---

## 4.8 Mail Flow Rules (Transport Rules)

Mail flow rules let you intercept, modify, or block messages based on conditions — a powerful tool for compliance and spam management.

**Common use cases:**
- Add a legal disclaimer to all outbound email
- Block emails with certain attachment types (e.g., `.exe`)
- Route emails matching a pattern to a specific mailbox
- Add encryption to emails containing sensitive keywords

### Creating a Mail Flow Rule

1. In EAC, go to **Mail flow → Rules**
2. Click **+ Add a rule**
3. Choose a template or **Create a new rule**
4. Define:
   - **Conditions** (when to apply — e.g., "sender is outside the org", "subject contains 'invoice'")
   - **Actions** (what to do — e.g., "add disclaimer", "redirect to...")
   - **Exceptions** (when NOT to apply)
5. Set the rule to **Enforced** when ready (or **Audit** to test first)

> **Best Practice:** Always test a new mail flow rule in Audit mode first. A misconfigured rule can disrupt all email for the organization.

---

## 4.9 Accepted Domains

Accepted domains are the email domains the tenant can receive mail for. If a client has multiple business names with different domains, each must be added here.

1. In EAC, go to **Mail flow → Accepted domains**
2. You'll see the tenant's default `.onmicrosoft.com` domain and any custom domains
3. Each domain is marked as **Authoritative** (Exchange hosts the mailboxes) or **Internal Relay** (Exchange routes to another mail server)

---

## 4.10 Setting Out-of-Office for a User

When a user is away and can't set it themselves:

1. In the main admin center (admin.microsoft.com), go to **Users → Active users**
2. Click the user, click the **Mail** tab
3. Click **Manage automatic replies**
4. Toggle it on, set the message for internal and external senders
5. Click **Save**

---

## Knowledge Check

1. What is the difference between a shared mailbox and a distribution group?
2. A user needs to send email from `support@contoso.com` without showing "on behalf of" — which delegation type is needed?
3. Where would you go to add a legal disclaimer to all outbound emails?
4. What license is required for a shared mailbox up to 50 GB?
5. How do you add a second email address (alias) to a user's mailbox?

---

[← Module 3: License Management](./module-03-licenses.md) | [Next: Module 5 – Microsoft Teams →](./module-05-teams.md)
