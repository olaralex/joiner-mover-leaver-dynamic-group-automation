# Joiner-Mover-Leaver Lab in Microsoft Entra ID

[Română](README.ro.md) | **English**

An identity and access management (IAM) lab that simulates the employee lifecycle at a fictional company: joining, transferring, going on leave and leaving. The steps are done by hand in the Microsoft Entra admin center, then repeated with dynamic groups that move access automatically.

## Contents

- [What it demonstrates](#what-it-demonstrates)
- [Environment](#environment)
- [Part 1: the lifecycle by hand](#part-1-the-lifecycle-by-hand)
- [Part 2: the automated lifecycle](#part-2-the-automated-lifecycle)
- [Errors encountered](#errors-encountered)
- [Limitations](#limitations)
- [Takeaways](#takeaways)
- [Inspiration](#inspiration)

## What it demonstrates

| Scenario | User | Result |
|---|---|---|
| Joiner | Ioana Matei | The account gets a single group, the one for the role |
| Mover | Mihai Ionescu | Old access left after a transfer (privilege creep) is found and removed |
| Leaver | Elena Radu | Account disabled, sessions revoked, group removed, sign-in refused |
| Leave and return | Ana Popescu | Access suspended, then restored |
| Privilege escalation | Cont Test | An addition to a privileged group is found in the audit log |
| Automated cycle | Dan Marin | Changing the department and disabling the account update the groups automatically |

## Environment

The lab uses two separate Entra tenants, because the P2 trial was activated in a different organization from the one used in Part 1.

| | Part 1 | Part 2 |
|---|---|---|
| License | Entra ID Free | Entra ID P2 (trial) |
| Groups | Security, members added by hand (`SG-*`) | Security, members calculated from attributes (`DG-*`) |

The employees are fictional. Domains, the organization name, the personal email address and identifiers are masked in the screenshots.

## Part 1: the lifecycle by hand

### Preparing the tenant

Administration is done from a dedicated account, `admin.lab`, separate from the personal account.

![User list with Admin Lab and the initial account](screenshots/01-tenant-users.png)

Access is organized into five security groups with manually added members (*Assigned*): `SG-Operations`, `SG-HR`, `SG-Finance`, `SG-IT-Support` and `SG-IT-Security`.

![Creating the SG-IT-Security group](screenshots/02-new-security-group.png)

![The five security groups](screenshots/03-security-groups.png)

Each fictional employee gets a department and a job title. This table stands in for an HR system: it states what access each person should have.

| User | Department | Job title | Group |
|---|---|---|---|
| Ana Popescu | Operations | Technician | `SG-Operations` |
| Mihai Ionescu | HR | HR Analyst | `SG-HR` |
| Elena Radu | Finance | Finance Analyst | `SG-Finance` |
| Radu Dobre | IT | IT Admin | `SG-IT-Support` |
| Cont Test (test account) | - | - | none |

![Creating the account for Mihai Ionescu, HR Analyst](screenshots/04-create-mihai-hr.png)

![Creating the Cont Test account with no department](screenshots/05-create-cont-test.png)

### Joiner: Ioana Matei

Ioana Matei joins Operations as a Technician.

![Creating the account for Ioana Matei](screenshots/06-joiner-create-ioana.png)

Signing in with the new account shows a single group, `SG-Operations`. This is least privilege: access comes from the role.

![Ioana Matei sees only the SG-Operations group](screenshots/07-joiner-ioana-one-group.png)

The audit log records `Add user` and, one second later, `Add member to group`.

![Audit log with Add user and Add member to group](screenshots/08-joiner-audit-log.png)

### Mover: Mihai Ionescu

Mihai Ionescu moves from HR to Finance. The account is deliberately added to the new group without being removed from the old one. The result is privilege creep: old access survives the transfer.

![Mihai Ionescu in SG-Finance and SG-HR at the same time](screenshots/09-mover-privilege-creep.png)

After the correction, `SG-HR` has no members and Mihai remains in `SG-Finance`.

![SG-HR with no members](screenshots/10-mover-sg-hr-empty.png)

![SG-Finance with Elena Radu and Mihai Ionescu](screenshots/11-mover-sg-finance-members.png)

### Leaver: Elena Radu

The starting point is an open session in the My Apps portal.

![The open session for Elena Radu](screenshots/12-leaver-elena-active-session.png)

The account is disabled, then its sessions are revoked.

![Disabled account and the revoke sessions confirmation](screenshots/13-leaver-disabled-revoke-sessions.png)

The `SG-Finance` group is still assigned, so disabling an account does not remove its access by itself. The membership has to be removed separately.

![SG-Finance still appears in Elena's profile](screenshots/14-leaver-elena-group-before-removal.png)

![Removing Elena from SG-Finance](screenshots/15-leaver-remove-from-group.png)

A new sign-in is refused. The account stays disabled rather than deleted, so it can still be investigated.

![Sign-in for Elena Radu is refused](screenshots/16-leaver-sign-in-blocked.png)

### Leave and return: Ana Popescu

During leave, access is suspended but the group is kept.

![Ana Popescu in SG-Operations](screenshots/17-leave-ana-group-kept.png)

![Revoking sessions for Ana Popescu](screenshots/18-leave-ana-revoke-sessions.png)

While the account is disabled, sign-in fails.

![Sign-in for Ana Popescu is refused](screenshots/19-leave-ana-sign-in-blocked.png)

On return, the account is re-enabled and sign-in works again.

![Ana Popescu signed in after returning](screenshots/20-leave-ana-back.png)

### Incident: privilege escalation

`Cont Test` is added to the privileged `SG-IT-Security` group with no HR request behind it. The events below come from the audit log exported for this account on 22 December 2026.

| Time (UTC) | Activity | Actor | Detail |
|---|---|---|---|
| 20:15:33 | `Update PasswordProfile` | `admin.lab` | Password change becomes mandatory |
| 20:15:33 | `Add user` | `admin.lab` | The account is created |
| **21:17:28** | **`Add member to group`** | `admin.lab` | **Added to `SG-IT-Security`** |
| 21:20:41 | `Update StsRefreshTokenValidFrom Timestamp` | `admin.lab` | Sessions are revoked |
| 21:20:41 | `Update user` | `admin.lab` | The same revocation, logged as an account change |

- **Detection:** the `Add member to group` event in the audit log.
- **Impact:** an account with no role in the company ends up in a privileged group.
- **Containment:** sessions are revoked after 3 minutes and 13 seconds.
- **Cause:** a change made directly by an administrator, with no approved request (simulated).
- **Prevention:** approval for privileged groups and an alert on every new member.

## Part 2: the automated lifecycle

### Dynamic groups

Members are calculated from account attributes. The rule for `DG-HR`:

```text
(user.department -eq "HR") -and (user.accountEnabled -eq true)
```

The `accountEnabled` condition automatically removes a disabled account from the group.

![The dynamic rule for DG-HR](screenshots/21-dynamic-rule-hr.png)

![The dynamic groups DG-Finance, DG-HR and DG-IT-Admins](screenshots/22-dynamic-groups.png)

In this tenant, the department for Mihai Ionescu is Finance. The rule adds the account to `DG-Finance`, alongside the manual `SG-Finance` group.

![Mihai Ionescu in DG-Finance and SG-Finance](screenshots/25-mihai-dynamic-group.png)

### Application access through groups

The `Portal-Laborator` application is assigned to the three dynamic groups, not to individual users.

![Groups assigned to the Portal-Laborator application](screenshots/23-app-assigned-groups.png)

### Conditional Access

The `CA01-Toti-MFA` policy ("everyone, MFA") covers all users. The administrator account is excluded so that it cannot lock itself out. The screenshot shows the policy in *Report-only*, before any target resources are selected, so it does not enforce MFA yet.

![The CA01-Toti-MFA policy in Report-only](screenshots/28-conditional-access-ca01.png)

### Full cycle: Dan Marin

| Stage | Only manual action | What Entra does |
|---|---|---|
| Joiner | Account created with department HR | Adds it to `DG-HR` |
| Mover | Department changed to Finance | Removes it from `DG-HR` and adds it to `DG-Finance` |
| Leaver | Account disabled | Removes it from `DG-Finance` |

**Joiner.** The account is created with no group chosen by hand and ends up in `DG-HR`.

![Creating the account for Dan Marin in HR](screenshots/29-dan-create-hr.png)

![Dan Marin in DG-HR](screenshots/30-dan-joins-dg-hr.png)

![Dan Marin sees the dynamic group DG-HR](screenshots/31-dan-my-groups.png)

**Mover.** Only the job information changes. Unlike in Part 1, the old access disappears by itself.

![The department for Dan Marin becomes Finance](screenshots/32-dan-department-finance.png)

![DG-HR has no members left](screenshots/33-dg-hr-empty.png)

![Dan Marin appears in DG-Finance](screenshots/34-dg-finance-three-members.png)

**Leaver.** Once disabled, the account no longer matches the rule and leaves `DG-Finance`.

![The account for Dan Marin is disabled](screenshots/35-dan-disabled.png)

![Validate Rules shows Dan Marin is no longer in the group](screenshots/36-validate-rule-not-in-group.png)

![DG-Finance after Dan Marin leaves](screenshots/37-dg-finance-after-leaver.png)

## Errors encountered

**`AADSTS900023` while testing the application.** The sign-in URL still contained the `TENANT_ID` placeholder. Replace it with the Directory (tenant) ID, and `CLIENT_ID` with the Application (client) ID, both from the application's Overview page.

![The AADSTS900023 error](screenshots/24-error-aadsts900023.png)

**Error 403, "This web app is stopped".** The page opened during testing was stopped and not accepting requests.

![Error 403, web app stopped](screenshots/26-error-403-app-stopped.png)

**Locked account in the account picker.** The browser remembered accounts from both tenants, and the one selected, Elena Radu, was the account disabled in Part 1. A separate private window for each user avoids the mix-up.

![Accounts from both tenants in the same browser](screenshots/27-account-picker-locked.png)

## Limitations

- The screenshots do not include a successful sign-in to `Portal-Laborator` or the refusal of an unassigned user.
- Conditional Access is documented only in *Report-only* mode.
- For the incident, the exported log shows the session revocation, but not the account being removed from the group or disabled.
- The lab does not include an access review.

## Takeaways

1. A transfer has two steps: new access granted and old access removed. The second is the one that gets forgotten.
2. Disabling an account stops new sign-ins, but manually managed groups have to be removed separately.
3. Leave suspends access; departure also removes it.
4. Dynamic groups remove the forgotten step, as long as the HR data is correct.

## Inspiration

- [Entra-ID-IAM-Security-Lab](https://github.com/theBeardedITguy-Rick/Entra-ID-IAM-Security-Lab)
- [JML Dynamic Group Automation Lab](https://github.com/felipearborestrepo/-JML-Dynamic-Group-Automation-Lab-Joiner-Mover-Leaver-)
- [sailpoint-iiq-lifecycle-demo](https://github.com/ndeya97/sailpoint-iiq-lifecycle-demo)
