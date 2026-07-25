# Module 3: License Management

**Time to complete:** ~45 minutes  
**Video Reference:** [Microsoft 365 User Accounts & Licensing – How it REALLY Works!](https://www.youtube.com/watch?v=iVNWp8rdlzM)  
**Channel:** [@bearded365guy](https://www.youtube.com/@bearded365guy)  
**Also helpful:** [Assign Microsoft 365 Licenses Fast Using Groups](https://www.youtube.com/watch?v=Bn1CYcx1gC0)

---

## Learning Objectives

By the end of this module you will be able to:

- Understand the main Microsoft 365 license tiers
- Assign a license to a single user
- Remove a license from a user
- Use group-based licensing for efficiency
- Read the Billing → Licenses page to track usage
- Handle common licensing errors

---

## 3.1 Microsoft 365 License Tiers (Quick Reference)

As an MSP you'll see these plans most often:

| Plan | Best For | Includes |
|------|----------|---------|
| **Microsoft 365 Business Basic** | Budget-conscious SMBs | Exchange (50 GB), Teams, SharePoint, OneDrive, web/mobile apps only |
| **Microsoft 365 Business Standard** | Most SMBs | Everything in Basic + **desktop Office apps** (Word, Excel, etc.) |
| **Microsoft 365 Business Premium** | Security-focused SMBs | Everything in Standard + Intune, Defender for Business, Entra ID P1 |
| **Microsoft 365 E3** | Enterprise | Desktop apps, advanced compliance, Entra ID P1 |
| **Microsoft 365 E5** | Enterprise (full security) | E3 + Defender XDR, Purview, advanced analytics |
| **Exchange Online Plan 1** | Mailbox-only users | 50 GB mailbox, no other M365 apps |
| **Exchange Online Plan 2** | Mailbox + archiving | Unlimited archiving, litigation hold |

> **MSP Tip:** Most SMB clients run Business Basic or Business Standard. Push Business Premium for its security features — it's a key differentiator for your managed security offering.

---

## 3.2 Viewing Your License Inventory

1. Go to [https://admin.microsoft.com](https://admin.microsoft.com)
2. Click **Billing → Licenses**
3. You'll see a list of all subscriptions with:
   - Total licenses purchased
   - Licenses assigned
   - Licenses available (unassigned)

This page is your inventory — check it before telling a client "you're out of licenses."

---

## 3.3 Assigning a License to a Single User

### Method 1: From the User Profile (Recommended for one-offs)

1. Go to **Users → Active users**
2. Click the user's name
3. Click the **Licenses and apps** tab
4. Check the box next to the license you want to assign
5. Expand the license to enable/disable specific apps (optional — leave all on by default)
6. Click **Save changes**

The user's mailbox and apps will be provisioned within a few minutes.

### Method 2: During User Creation

When adding a new user (Module 2), the wizard includes a license assignment step. Pick the plan here and the license is assigned automatically.

---

## 3.4 Removing a License

> **Warning:** Removing a license from a user will disable their mailbox access and Office apps. Data is retained for 30 days but the user cannot access it.

1. Go to **Users → Active users**, click the user
2. Click **Licenses and apps**
3. Uncheck the license
4. Click **Save changes**

**When to remove a license:**
- Employee termination (after data has been backed up or migrated)
- Downgrading a user to a lower-tier plan (assign new plan first, then remove old)

---

## 3.5 Switching a User to a Different License

Example: Upgrading a user from Business Basic to Business Premium.

1. Go to the user's **Licenses and apps** tab
2. **Check** the new license (Business Premium)
3. **Uncheck** the old license (Business Basic)
4. Click **Save changes**

Do this in one step so the user doesn't lose access momentarily.

---

## 3.6 Group-Based Licensing

For clients with consistent user groups (e.g., "All Employees get Business Standard"), group-based licensing saves time and prevents mistakes.

> **Requires:** Microsoft Entra ID (Azure AD) P1 — included in Business Premium and E3/E5. Not available on Basic or Standard unless you add Entra ID P1 separately.

### Setting Up Group-Based Licensing

1. Go to [https://entra.microsoft.com](https://entra.microsoft.com)
2. Navigate to **Groups → All groups**
3. Select the group (or create a new security group)
4. Click **Licenses** in the group's left menu
5. Click **+ Assignments**
6. Select the license plan to assign to all group members
7. Click **Save**

Now any user added to the group automatically receives the license. Any user removed from the group automatically loses the license.

---

## 3.7 Handling License Errors

### "You don't have enough licenses"

The client has used all their purchased licenses.

**Fix:** Go to **Billing → Purchase services** and add more licenses, or free up licenses from inactive accounts.

### "The license cannot be assigned due to a conflict"

Some licenses conflict (e.g., two plans that include the same service, like Exchange Online, can't both be assigned to the same user).

**Fix:** Remove the conflicting license first, then assign the new one.

### License not activating (user can't open Office apps)

- Check the user is signed into Office with their M365 account
- Verify the license is actually assigned and shows as active
- Try signing out of Office on all devices and back in

---

## 3.8 Reporting on License Usage

1. Go to **Reports → Usage**
2. Select **Microsoft 365 apps usage** or **Active users** report
3. These show which licensed users are actually using their apps — useful for right-sizing a client's subscription

> **Business Conversation:** If 30 of a client's 50 Business Standard users haven't opened a desktop Office app in 90 days, you might save them money by downsizing those 30 to Business Basic. This builds trust and is a value-add conversation.

---

## Knowledge Check

1. A new employee needs email, Teams, and desktop Word/Excel. Which license tier is the minimum they need?
2. A user is leaving the company. What should you do with their license?
3. How many licenses are available on a tenant? Where do you check?
4. What Entra ID feature lets you automatically assign licenses based on group membership?
5. Why might assigning two licenses to the same user cause a conflict?

---

[← Module 2: User Management](./module-02-user-management.md) | [Next: Module 4 – Exchange Online →](./module-04-exchange.md)
