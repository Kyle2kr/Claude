# Module 2: User Management

**Time to complete:** ~60 minutes  
**Video Reference:** [New Microsoft 365 Admin? Start Here! – The Bearded 365 Guy](https://www.youtube.com/watch?v=_aoaeXvlX2Q)  
**Channel:** [@bearded365guy](https://www.youtube.com/@bearded365guy)

---

## Learning Objectives

By the end of this module you will be able to:

- Create a new user account in Microsoft 365
- Bulk-import users via CSV
- Assign and modify admin roles
- Reset passwords and manage sign-in
- Understand guest users vs. member users
- Delete and restore users

---

## 2.1 Understanding User Types

| Type | Description | Has Mailbox? |
|------|-------------|-------------|
| **Member (licensed)** | Internal employee with a license | Yes (with Exchange license) |
| **Member (unlicensed)** | Account exists but no M365 license assigned | No |
| **Guest** | External user invited to Teams/SharePoint | No (uses their own org's mailbox) |
| **Contact** | External email address shown in GAL only | No |

---

## 2.2 Creating a Single User

### Step-by-Step

1. Go to [https://admin.microsoft.com](https://admin.microsoft.com)
2. In the left nav, click **Users → Active users**
3. Click **+ Add a user**
4. Fill in the required fields:

| Field | Notes |
|-------|-------|
| **First name / Last name** | Use the employee's full legal name |
| **Display name** | How the name appears in email and Teams (usually "First Last") |
| **Username** | This becomes their email address — confirm the domain is correct |
| **Password** | Auto-generate is recommended; check "Require this user to change their password when they first sign in" |

5. On the **Assign product licenses** step — assign a license now, or skip and do it later (covered in Module 3)
6. On the **Optional settings** step, you can set:
   - **Job title, Department, Office** — useful for the Global Address List
   - **Admin roles** — leave as "User (no admin access)" for standard employees
7. Click **Finish adding**
8. Note down or copy the temporary password before closing

> **Important:** The user's UPN (username@domain.com) is their primary sign-in and their email address. Make sure you select the right domain if the client has multiple domains.

---

## 2.3 Editing an Existing User

1. Go to **Users → Active users**
2. Click the user's display name to open their profile panel
3. Key tabs in the profile panel:

| Tab | What you can change |
|-----|---------------------|
| **Account** | Username, display name, aliases, sign-in status |
| **Devices** | Registered devices (Intune) |
| **Licenses and apps** | Assigned licenses and individual app toggles |
| **Mail** | Email aliases, out-of-office, mailbox permissions |
| **OneDrive** | Storage quota, access after departure |

---

## 2.4 Resetting a Password

1. In **Active users**, click the user's name
2. Click **Reset password** (in the panel or via the three-dot menu)
3. Choose auto-generate or set a specific password
4. Optionally check **Send password in email** to notify the user
5. Click **Reset password**

> **MSP Tip:** Always use "require password change on next sign-in" for security. If MFA is enforced (it should be), the user will be prompted to re-register their MFA method too.

---

## 2.5 Blocking and Unblocking Sign-In

When an employee leaves or an account is compromised:

1. In **Active users**, click the user's name
2. Click **Block sign-in** (under the three-dot menu or in the Account tab)
3. Confirm with **Save changes**

To unblock: follow the same steps and click **Unblock sign-in**.

> **Do this immediately** when an employee is terminated. Don't wait to delete the account — blocking buys time to migrate their mailbox/OneDrive data.

---

## 2.6 Bulk Import via CSV

When onboarding multiple users at once (e.g., a new client migration):

1. Go to **Users → Active users**
2. Click **+ Add multiple users**
3. Download the CSV template
4. Fill in the template — required columns:

```
User Name, First Name, Last Name, Display Name, Job Title, Department,
Office Number, Office Phone, Mobile Phone, Fax, Address, City,
State or Province, ZIP or Postal Code, Country or Region
```

5. Upload the completed CSV
6. Review any errors in the validation step
7. Assign licenses (or skip to assign later)
8. Click **Add users**

> **CSV Tip:** The `User Name` column is the full UPN, e.g., `jsmith@contoso.com`. Make sure all domains in the CSV are verified domains on the tenant.

---

## 2.7 Admin Roles

Admin roles grant elevated access. Assign the minimum required — follow the principle of least privilege.

### Common Roles for MSP Work

| Role | What it can do |
|------|---------------|
| **Global Administrator** | Full access to everything — use sparingly |
| **User Administrator** | Create/edit/delete users, reset passwords |
| **License Administrator** | Assign and remove licenses |
| **Exchange Administrator** | Full Exchange Online admin |
| **Teams Administrator** | Full Teams admin |
| **SharePoint Administrator** | Full SharePoint admin |
| **Helpdesk Administrator** | Reset passwords for non-admin users only |
| **Global Reader** | Read-only access to all admin settings |
| **Billing Administrator** | Manage subscriptions and invoices |

### Assigning a Role

1. Go to **Users → Active users**, click the user
2. Click the **Account** tab
3. Under **Roles**, click **Manage roles**
4. Select **Admin center access** and choose the appropriate role(s)
5. Click **Save changes**

---

## 2.8 Deleting and Restoring Users

### Deleting a User

1. In **Active users**, select the user's checkbox
2. Click **Delete user**
3. Confirm deletion

Deleted users move to **Users → Deleted users** and are retained for **30 days**.

### Restoring a Deleted User

1. Go to **Users → Deleted users**
2. Select the user
3. Click **Restore user**
4. Assign a new password if prompted

> After 30 days, the account and its mailbox are permanently deleted. If you need to keep data longer, assign a license and set a litigation hold in Exchange before deleting.

---

## 2.9 Guest Users

Guest users are external people (partners, vendors) invited into Teams or SharePoint.

- They authenticate with their own Microsoft account or a one-time passcode
- They appear in **Users → Guest users**
- They don't consume a Microsoft 365 license (though some features like Teams calling require a license)
- Their access can be revoked by removing them from Teams/SharePoint or deleting the guest account

---

## Knowledge Check

1. What is the difference between blocking a user's sign-in and deleting the account?
2. How long are deleted users retained before permanent deletion?
3. A new client has 50 users to onboard. What feature would you use instead of creating them one by one?
4. Which admin role would you assign to a helpdesk technician who only needs to reset passwords for standard employees?
5. What UPN format does a user's username take?

---

[← Module 1: Admin Center](./module-01-admin-center.md) | [Next: Module 3 – License Management →](./module-03-licenses.md)
