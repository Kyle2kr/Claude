# Module 7: Security & Compliance Basics

**Time to complete:** ~60 minutes  
**Video Reference:** [Lock Down Your Microsoft 365: Your Essential Security Policies – Jonathan Edwards](https://365forall.com/lock-down-your-microsoft-365-your-essential-security-policies-video-by-jonathan-edwards/)  
**Channel:** [@bearded365guy](https://www.youtube.com/@bearded365guy)  
**Course resource:** [Secure & Manage Microsoft 365 for MSPs – Bearded 365 Guy](https://course.bearded365guy.com/)

---

## Learning Objectives

By the end of this module you will be able to:

- Enable and enforce Multi-Factor Authentication (MFA)
- Understand Microsoft Secure Score and use it to prioritize improvements
- Apply Security Defaults or configure Conditional Access policies
- Identify the key areas of the Microsoft 365 Security Center
- Set up basic anti-phishing and anti-spam protections
- Explain compliance fundamentals to a client

---

## 7.1 Why Security Matters for MSPs

Security is not a checkbox — it's a continuous service you deliver. As the admin on a client's tenant, you are responsible for:

- Protecting against account takeover (the #1 M365 threat)
- Ensuring client data doesn't leak outside the organization
- Maintaining compliance with industry regulations (HIPAA, PCI, etc.)
- Being able to investigate and respond to security incidents

A single compromised admin account can result in ransomware, data theft, and regulatory penalties. This module covers the baseline controls every client should have.

---

## 7.2 Multi-Factor Authentication (MFA)

MFA is the single most effective control against account compromise. Microsoft reports that MFA blocks 99.9% of automated account attacks.

### Option A: Security Defaults (Simplest — recommended for most SMB clients)

Security Defaults is a pre-configured baseline Microsoft provides for free. It:
- Requires MFA for all users (enforced at next sign-in)
- Requires MFA always for admins
- Blocks legacy authentication protocols (a major attack vector)

**Enabling Security Defaults:**
1. Go to [https://entra.microsoft.com](https://entra.microsoft.com)
2. Navigate to **Overview → Properties**
3. Click **Manage Security defaults** (at the bottom)
4. Toggle to **Enabled**
5. Click **Save**

> **Important:** Security Defaults and Conditional Access are mutually exclusive. If you enable Conditional Access, turn off Security Defaults first.

### Option B: Conditional Access (More control — requires Entra ID P1 / Business Premium)

Conditional Access lets you create granular policies: "require MFA when signing in from outside the office network" or "block access from certain countries."

**Creating a basic MFA policy:**
1. Go to [https://entra.microsoft.com](https://entra.microsoft.com)
2. Navigate to **Protection → Conditional Access**
3. Click **+ New policy**
4. Name it (e.g., "Require MFA for All Users")
5. **Assignments:**
   - Users: All users (exclude your break-glass admin account)
   - Cloud apps: All cloud apps
6. **Access controls → Grant:** Select **Require multi-factor authentication**
7. Set **Enable policy** to **On**
8. Click **Create**

> **Break-Glass Account:** Always have one Global Admin account excluded from Conditional Access policies, stored in a physical vault. If your MFA provider has an outage, this account lets you still access the tenant.

---

## 7.3 Microsoft Secure Score

Secure Score is Microsoft's built-in security measurement tool. It grades your tenant's security posture out of a possible total score and recommends specific actions.

### Accessing Secure Score

1. Go to [https://security.microsoft.com](https://security.microsoft.com)
2. Click **Secure Score** in the left nav

### Reading the Score

- **Your score / Max score:** e.g., 245 / 600
- **Recommended actions:** A prioritized list of improvements, each with a point value and implementation instructions
- **History:** Track improvement over time

### Using Secure Score with Clients

Secure Score is an excellent client conversation tool:
- Run it on day one of a new engagement as a baseline
- Set a target score (e.g., "we'll get you to 300 points in 90 days")
- Use it in QBRs to show security improvement
- The improvement in points = quantified security value

---

## 7.4 The Microsoft 365 Security Center

The Security Center at [https://security.microsoft.com](https://security.microsoft.com) is the hub for all security monitoring and response.

| Section | What you'll find there |
|---------|----------------------|
| **Incidents & alerts** | Security events across the tenant |
| **Secure Score** | Tenant security rating and recommendations |
| **Threat analytics** | Threat intelligence reports from Microsoft |
| **Email & collaboration** | Threat Explorer, Attack Simulator, Safe Links/Attachments status |
| **Identities** | Risky users and sign-in activity (requires Entra ID P2 for full features) |
| **Endpoints** | Defender for Endpoint (device security) |

---

## 7.5 Protecting Email: Anti-Phishing, Anti-Spam, and Safe Links

Defender for Office 365 (included in Business Premium, E3/E5) provides advanced email protections.

### Anti-Phishing Policy

1. In the Security Center, go to **Email & collaboration → Policies & Rules → Threat policies → Anti-phishing**
2. The **Default policy** applies to all users
3. Key settings to review:
   - **Phishing email threshold:** Set to **2 - Aggressive** for better protection
   - **Impersonation:** Add key executives' names and domains to protect against impersonation
   - **Enable mailbox intelligence:** On — uses AI to learn normal sending patterns

### Safe Links

Safe Links rewrites URLs in emails and scans them at click-time to check if they've become malicious since delivery.

1. In **Threat policies → Safe Links**
2. The **Built-in protection** policy covers all users as a baseline
3. For Business Premium clients, configure the **Standard preset security policy** for better protection:
   - Go to **Threat policies → Preset security policies**
   - Enable **Standard protection** and assign all users

### Safe Attachments

Safe Attachments detonates email attachments in a sandbox before delivery.

1. In **Threat policies → Safe Attachments**
2. Enable for all users — this is especially important for Business Premium clients

---

## 7.6 Anti-Spam

1. In **Threat policies → Anti-spam**
2. The **Default inbound policy** controls spam handling
3. Review the **Spam** and **High confidence spam** actions — "Move to Junk Email folder" is the default
4. Set **Bulk email threshold** to **6** for tighter control (lower = stricter)

---

## 7.7 Blocking Legacy Authentication

Legacy authentication protocols (POP3, IMAP, SMTP AUTH, ActiveSync without modern auth) don't support MFA — they're a major attack vector.

**If using Security Defaults:** Legacy auth is already blocked — nothing to do.

**If using Conditional Access:**
1. In Entra ID, create a new Conditional Access policy
2. Assign it to All users
3. **Conditions → Client apps:** Select legacy authentication clients only
4. **Access controls → Grant:** Block access
5. Enable the policy

> **Before blocking:** Check if any clients use legacy email apps (Outlook 2010/2013, Apple Mail with basic auth). These will break. Migrate them to modern auth apps first.

---

## 7.8 Compliance Center Overview

The Compliance Center at [https://compliance.microsoft.com](https://compliance.microsoft.com) handles data governance.

| Feature | What it does |
|---------|-------------|
| **Data Loss Prevention (DLP)** | Prevents sensitive data (SSNs, credit cards) from being shared outside the org |
| **Retention policies** | Automatically keep or delete content after a time period |
| **Sensitivity labels** | Label documents as Confidential, Internal, etc. — can encrypt and restrict access |
| **eDiscovery** | Search mailboxes and SharePoint for legal holds and investigations |
| **Audit log** | Full audit trail of admin and user activity |

> **For SMB clients:** Focus on DLP and Retention policies. For regulated industries (legal, healthcare, financial), the full compliance suite becomes critical.

---

## 7.9 MSP Security Baseline Checklist

Use this for every new client you onboard:

- [ ] MFA enabled for all users (Security Defaults or Conditional Access)
- [ ] Legacy authentication blocked
- [ ] Global Admin accounts secured with dedicated admin accounts (not daily-use accounts)
- [ ] Break-glass account created and documented
- [ ] Secure Score baseline documented
- [ ] Safe Links and Safe Attachments enabled
- [ ] Anti-phishing policy configured with executive impersonation protection
- [ ] External sharing in SharePoint reviewed and locked down
- [ ] Teams Guest Access reviewed
- [ ] Audit logging enabled (verify at compliance.microsoft.com → Audit)

---

## Knowledge Check

1. What is the single most effective control to prevent account compromise in Microsoft 365?
2. What is the difference between Security Defaults and Conditional Access?
3. What does Microsoft Secure Score measure and why is it useful for client conversations?
4. Why are legacy authentication protocols a security risk?
5. What is the purpose of a break-glass account?

---

## Congratulations — Course Complete!

You've covered all the core areas of Microsoft 365 administration. Here's what to do next:

### Recommended Next Steps

1. **Get hands-on time** in a test tenant — spin up a free CDX demo tenant and run through every module's exercises
2. **Subscribe to Jonathan Edwards** on YouTube [@bearded365guy](https://www.youtube.com/@bearded365guy) — he posts regular updates as M365 changes
3. **Explore the full course** at [course.bearded365guy.com](https://course.bearded365guy.com) for deep MSP-focused training
4. **Microsoft Learn paths:**
   - [Explore Microsoft 365 administration](https://learn.microsoft.com/en-us/training/paths/explore-microsoft-365-administration/)
   - [Manage Microsoft Teams](https://learn.microsoft.com/en-us/training/paths/manage-microsoft-teams/)
5. **Consider the MS-102 exam** (Microsoft 365 Administrator Expert) as a certification goal

### Quick Reference Card

| Task | Where to go |
|------|------------|
| Add/manage users | admin.microsoft.com → Users |
| Assign licenses | admin.microsoft.com → Billing → Licenses |
| Manage mailboxes, shared mailboxes, groups | admin.exchange.microsoft.com |
| Manage Teams settings, policies | admin.teams.microsoft.com |
| Manage SharePoint sites and sharing | [tenant]-admin.sharepoint.com |
| MFA and Conditional Access | entra.microsoft.com |
| Security monitoring and Secure Score | security.microsoft.com |
| Compliance, DLP, retention | compliance.microsoft.com |
| Check service outages | admin.microsoft.com → Health → Service Health |

---

[← Module 6: SharePoint](./module-06-sharepoint.md) | [← Back to Course Index](./index.md)
