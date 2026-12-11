# Microsoft Entra ID Tenant Lab

**Identity Lifecycle & Conditional Access | Microsoft Entra ID, Microsoft 365 Business Premium**

## Project Overview

This project documents a hands-on Microsoft Entra ID lab. I created a cloud tenant for Qorvane Consulting, a fictional professional services firm invented for this project, and administered it in the role of IT Administrator.

The lab covers the core identity work an administrator performs: provisioning users and groups, assigning licences, enforcing multifactor authentication (MFA) with a Conditional Access policy I designed, and running a complete joiner and leaver cycle.

## Business Problem

A small firm moving to Microsoft 365 needs its identities set up securely from day one:

- Staff accounts structured by department, with access granted through groups rather than individual permissions
- MFA enforced by policy, not left to each user to switch on
- No staff account holding administrative privileges it does not need
- A joiner process that provisions a new starter correctly, and a leaver process that removes access immediately when someone departs

## Objectives

- Build a cloud-only Entra ID tenant with department security groups.
- Provision six staff accounts with job titles, departments, and employee IDs.
- Assign Microsoft 365 Business Premium licences.
- Replace security defaults with a Conditional Access policy requiring MFA.
- Pilot the policy safely before enforcing it.
- Run and document a full joiner and leaver identity lifecycle.

## Tools & Technologies

- **Microsoft Entra ID** (Premium P1, included with Business Premium) - identity, groups, and Conditional Access
- **Microsoft 365 Business Premium** - tenant and user licences
- **Microsoft 365 admin centre** - licence assignment and user management
- **Conditional Access** - MFA enforcement policy
- **Multifactor authentication** - admin account protection and policy grant control

## Tenant Scope

| Item | Value |
| --- | --- |
| Organisation | Qorvane Consulting (fictional) |
| Tenant domain | qorvane.onmicrosoft.com |
| Licence | Microsoft 365 Business Premium (Entra ID Premium P1) |
| Identity model | Cloud-only (Entra Connect disabled, no on-premises Active Directory) |
| Departments | IT, Finance, HR, Operations |
| Staff accounts | 6, plus 1 joiner/leaver test account |
| Administrative roles on staff accounts | None |

## Implementation Approach

### 1. Tenant and Licences

I created the tenant on a Microsoft 365 Business Premium trial. Business Premium includes Entra ID Premium P1, which is the licence tier that unlocks Conditional Access. The tenant is cloud-only, so Microsoft Entra Connect stays disabled. There is no on-premises directory to synchronise.

![Business Premium licences in the tenant](screenshots/01-licences-page.png)

*Business Premium licences available in the Qorvane tenant.*

### 2. Groups Before Users

I created four security groups with assigned membership before creating any users: IT Support, Finance, HR, and Operations. Access in this tenant is granted through group membership, so a joiner receives the right access by being added to one group, and a leaver loses it the same way.

![Department security groups](screenshots/02-groups-created.png)

*The four department security groups. The remaining groups are Microsoft defaults.*

### 3. User Provisioning

I created six staff accounts, each with a job title, department, employee ID (QV-001 to QV-006), full-time employee type, and Canada as the usage location so licences could be assigned. Each user was added to their department group and assigned a Business Premium licence.

| Employee ID | User | Job title | Department | Group |
| --- | --- | --- | --- | --- |
| QV-001 | Maya Osei | IT Support Analyst | IT | IT Support |
| QV-002 | Daniel Kerr | Systems Administrator | IT | IT Support |
| QV-003 | Priya Nair | Finance Officer | Finance | Finance |
| QV-004 | Tom Alvarez | Accounts Payable Clerk | Finance | Finance |
| QV-005 | Grace Liu | HR Coordinator | HR | HR |
| QV-006 | Noah Bennett | Operations Coordinator | Operations | Operations |

No staff account was given an Entra ID administrative role. The only administrator in the tenant is my admin account, with MFA registered. That is least privilege applied from the start, not cleaned up afterwards.

![Staff accounts created](screenshots/03-users-created.png)

*The six staff accounts in the tenant, each in its department group.*

### 4. Conditional Access Policy

Security defaults were enabled on the new tenant. Security defaults are Microsoft's one-size-fits-all starter protection: one switch, no configuration. They cannot run alongside Conditional Access, because both would be trying to control the same sign-ins. Since Business Premium includes P1, I disabled security defaults and replaced them with a policy I designed: **Require MFA for IT Support**.

- **Included:** the IT Support group
- **Excluded:** my admin account, so a policy mistake can never lock the only administrator out of the tenant
- **Target resources:** all cloud apps
- **Grant control:** require multifactor authentication

I scoped the policy to IT Support first for three reasons. IT accounts carry the most privilege, so they are the highest-value target for an attacker. A two-person pilot keeps the blast radius small if something is wrong. And IT staff can support themselves through MFA enrolment before helping other departments.

The policy ran in **report-only** mode first, evaluated but not enforced, so I could confirm the configuration before it affected anyone.

![Conditional Access policy in report-only mode](screenshots/05-conditional-access-report-only.png)

*The policy in report-only mode: one group included, my admin account excluded, MFA required.*

Because the policy targets a group rather than named individuals, any future IT Support joiner is covered automatically the moment they join the group. No policy edit is needed.

### 5. Joiner Process

To test the identity lifecycle, I provisioned a seventh account as a new starter: Sofia Marino (QV-007), Operations Assistant. Following the same pattern as the standing workforce, I created the account, assigned a Business Premium licence, and added her to the Operations group. She received no administrative role.

![Joiner account provisioned](screenshots/06-joiner-created.png)

*Sofia Marino provisioned, licensed, and added to Operations, with no administrator access.*

### 6. Leaver Process

I then ran the leaver process on Sofia's account, in this order:

1. **Blocked sign-in first.** From that moment the account could not be used, even with the correct password. Blocking sign-in also revokes existing session tokens.
2. **Removed group membership.** Taking her out of Operations stripped the access that membership granted.
3. **Removed the licence.** The Business Premium licence returned to the pool for the next joiner.

The order is the point. Access is cut first, tidy-up second. Every minute a departed employee's account stays enabled is exposure.

I did not delete the account. Leaver accounts are normally disabled and retained for a period for audit and data recovery, then deleted later under a retention policy.

![Leaver account disabled](screenshots/07-leaver-disabled.png)

*Sign-in blocked and Operations membership removed. The account is retained, disabled, for audit.*

### 7. Policy Enforcement

With the configuration confirmed in report-only mode, I switched the policy to **On**. IT Support sign-ins now require MFA under a policy I designed, scoped, and tested, sitting alongside Microsoft's managed baseline policies.

![Conditional Access policy enforced](screenshots/08-conditional-access-on.png)

*Require MFA for IT Support, state On, next to Microsoft's managed policies.*

## Key Learnings

### Security defaults and Conditional Access are alternative authorities

Both control the same sign-ins, so Microsoft forces a choice. Paying for P1 means using Conditional Access and turning the starter protection off deliberately, in the right order, with admin MFA already registered.

### The admin exclusion is lockout insurance

Excluding the administrator account from every Conditional Access policy guarantees a way back in to repair a misconfigured policy. It costs nothing and prevents the worst failure mode in identity administration.

### Report-only mode is how enforcement is tested safely

A policy can be evaluated against real sign-ins before it blocks or challenges anyone. Pilot group first, report-only second, enforcement third.

### Group-based targeting makes the lifecycle automatic

Policies and access attached to groups apply to joiners the moment they are added and fall away when leavers are removed. Naming individuals in policies does not scale and is easy to forget during offboarding.

### Leaver order matters more than leaver completeness

A perfectly documented offboarding that happens a week late is worse than sign-in blocked within the hour and paperwork after. Cut access first.

## Recommendations

1. Expand the MFA policy from IT Support to all users, rather than relying on the Microsoft-managed baseline. Finance, HR, and Operations currently sit under managed policies, not my own.
2. Add a policy requiring a compliant device for sensitive applications.
3. Configure authentication methods for Microsoft Authenticator registration and self-service password reset with combined registration.
4. Automate joiner and leaver provisioning with lifecycle workflows instead of manual steps.
5. Review sign-in logs and report-only impact data before each policy expansion.

## Data Note

Qorvane Consulting, its staff, and all accounts in this project are fictional, created for this lab. No real company data, client environment, or employer system was used. Screenshots show only the fictional tenant.

## Project Context

My background is first-line IT support, and I am building toward identity and access management work. This lab moves Entra ID from something I had read about to something I have configured, tested, and can explain decision by decision, including the trade-offs and the gaps I would close next.
