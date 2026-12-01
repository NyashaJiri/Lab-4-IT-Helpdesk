# Lab 4 · IT Helpdesk Lab

## Ticket 01 · Windows Account Lockout

**Scenario** · One user can’t sign in to a domain-joined Windows 11 PC.

**Result** · Confirmed the lockout, unlocked the account, and verified `LockedOut` changed from `True` to `False`.

## Overview

This project follows an **Active Directory account lockout incident from the initial Jira ticket through to resolution**. A user reports that they cannot sign in to Windows after entering the wrong password several times.

I review the request, assess its impact and urgency, communicate with the user, reproduce the error, investigate the account using **Active Directory Users and Computers, PowerShell, and Event Viewer**, and document the recovery in Jira.

The goal is to demonstrate a practical help desk workflow. **Understand the issue, gather evidence, restore access, verify the change, and leave useful ticket notes**.

This is a simulated incident. Identity verification and the final customer confirmation are assumed for the demonstration; a separate verification call and successful post-recovery sign-in are not shown.

## Lab Environment

- **Ticketing platform** · Jira Service Management, Vortex IT Helpdesk
- **Virtualization platform** · VMware Workstation
- **Domain controller** · DC Server (`dc.vortex.local`)
- **Client** · Windows 11 Client (`CLIENT_PC` in the lockout event)
- **Active Directory domain** · `vortex.local`
- **Lab user** · Squidward Tentacles (`squidward.tentacles`)
- **Tools** · Active Directory Users and Computers, Windows PowerShell, Event Viewer

## Project Objectives

- Review and triage a Windows sign-in incident in Jira.
- Communicate clearly with the user and explain the need for identity verification.
- Reproduce the reported sign-in error.
- Check whether the account is enabled, locked out, or expired.
- Investigate the lockout event in the domain controller's Security log.
- Unlock the account and verify its updated status.
- Record troubleshooting and recovery, and show where user confirmation belongs before resolving the ticket.

## Related Lab

This ticket builds on my [Active Directory and PowerShell Lab](https://github.com/NyashaJiri/Active-Directory-PowerShell-Lab) for the Windows Server and domain setup.

## 📺 Watch the Video:

[![Ticket 01: Windows Account Lockout video thumbnail](assets/ticket-01-windows-account-lockout-thumbnail.png)](https://youtu.be/jFOqEdRAVyA)

- **In this video, I walk through Ticket 01 from Jira triage to diagnosing and resolving a Windows account lockout.**

## 1. Ticket Review and Triage

### Step 1. Review the assigned request.

The request is titled **Unable to sign in to Windows**. The user reports entering the password incorrectly several times and then being unable to sign in even with the correct password. They could sign in previously and report that colleagues are not experiencing the same issue.

![Jira ticket describing the Windows sign-in problem.](phase-1/ticket-description.jpg)

*Screenshot shows the user's description, attached evidence, and Jira ticket details.*

### Step 2. Assess impact and urgency.

The incident affects one user's access to their work computer. In the recorded triage, **Impact** is set to **Minor / Localized**, **Urgency** to **High**, and **Priority** remains **Medium**.

![Impact, urgency, and priority fields in Jira.](phase-1/impact-and-urgency.jpg)

*Screenshot shows the impact and urgency selected for this lab ticket. These values reflect this scenario, rather than a universal priority rule.*

## 2. User Communication and Initial Notes

### Step 1. Acknowledge the incident.

I reply to the user, explain that I will investigate, and tell them that identity verification is required before restoring access. The video demonstrates the communication step; it does not record a separate identity-verification call.

![Initial customer response explaining the investigation and identity verification.](phase-2/customer-acknowledgement.jpg)

*Screenshot shows the customer-facing acknowledgement in Jira.*

### Step 2. Record the initial troubleshooting hypothesis.

The reported incorrect password attempts suggest an account lockout. I record that as an initial hypothesis, then check the client and directory account before treating it as confirmed.

![Internal Jira note identifying a possible account lockout.](phase-2/initial-internal-note.jpg)

*Screenshot shows the initial internal note. Customer replies and internal troubleshooting notes serve different purposes.*

## 3. Reproduce the Error and Inspect the Account

### Step 1. Check the Windows sign-in error.

The Windows client displays:

> The referenced account is currently locked out and may not be logged on to.

![Windows sign-in error confirming that the account is locked out.](phase-3/windows-lockout-error.jpg)

*Screenshot shows the error on the Windows 11 client for the lab user.*

### Step 2. Find the user in Active Directory Users and Computers.

On the domain controller, I search for Squidward and open the user's **Properties → Account** tab.

![Account tab for the affected user in Active Directory Users and Computers.](phase-3/ad-account-properties.jpg)

*Screenshot shows the affected account and the unlock-account option.*

### Step 3. Check account properties with PowerShell.

```powershell
Get-ADUser squidward.tentacles -Properties LockedOut,AccountExpirationDate,PasswordExpired |
    Select-Object Name,Enabled,LockedOut,AccountExpirationDate,PasswordExpired
```

The command reads the user's account properties. The pipe (`|`) passes the result to `Select-Object`, which displays the fields relevant to this investigation.

| Property | Recorded result | Finding |
| --- | --- | --- |
| `Enabled` | `True` | The account is enabled. |
| `LockedOut` | `True` | The account is locked out. |
| `AccountExpirationDate` | Blank | No account expiration date is returned. |
| `PasswordExpired` | `False` | The password is not marked as expired. |

![PowerShell output showing an enabled but locked-out account.](phase-3/powershell-account-check.jpg)

*Screenshot shows the account state before recovery.*

## 4. Investigate the Security Event

### Step 1. Search the domain controller's Security log.

I open **Event Viewer → Windows Logs → Security** and search for the affected user.

![Searching the Security event log for the affected user.](phase-4/security-log-search.jpg)

*Screenshot shows the search in Event Viewer.*

### Step 2. Review the account lockout event.

The recording shows [**Event ID 4740**](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-4740), identifying the locked-out account and **CLIENT_PC** as the caller computer.

![Event 4740 identifying the locked-out account and caller computer.](phase-4/account-lockout-event.jpg)

*Screenshot shows the account lockout event details. The event supports the lockout diagnosis; the user's ticket supplies the report of incorrect password attempts.*

## 5. Unlock the Account and Verify the Change

### Step 1. Unlock the account in Active Directory.

I return to the user's **Account** tab in Active Directory Users and Computers, select **Unlock account**, and apply the change.

![Unlock account option in the user's Account properties.](phase-5/unlock-account.jpg)

*Screenshot shows the account recovery step in Active Directory Users and Computers.*

### Step 2. Verify that the lockout flag has cleared.

```powershell
Get-ADUser squidward.tentacles -Properties LockedOut
```

The follow-up result shows **`LockedOut : False`**.

![PowerShell verification showing LockedOut False.](phase-5/verify-unlocked.jpg)

*Screenshot shows that the account is no longer locked out. This verifies the directory change; the user still needs to confirm that sign-in works.*

## 6. Document the Resolution and Close the Ticket

### Step 1. Ask the user to test sign-in.

I tell the user that the account has been unlocked and ask them to confirm they can sign in successfully.

![Customer reply confirming the unlock and requesting a sign-in test.](phase-6/customer-recovery-update.jpg)

*Screenshot shows the customer-facing reply being drafted after the account was unlocked.*

### Step 2. Add concise internal notes.

The troubleshooting notes cover the reproduced error, the Active Directory unlock, the PowerShell verification, and the need for user confirmation.

![Internal troubleshooting and recovery notes in Jira.](phase-6/resolution-notes.jpg)

*Screenshot shows the internal record of the troubleshooting and recovery actions.*

### Step 3. Record confirmation and resolve the request.

The closing note records simulated user confirmation. In the narration, this confirmation is explicitly assumed for the lab. The ticket is then marked **Resolved** with the resolution **Done**.

![Resolved Jira ticket with the final sign-in confirmation note.](phase-6/resolved-ticket.jpg)

*Screenshot shows the resolved ticket and the technician's confirmation note. The recording documents the confirmation in Jira rather than showing a separate customer reply or a post-recovery Windows desktop.*

## Project Outcomes & Key Achievements

- **Incident Triage** · Reviewed the user's report and assessed the scope and urgency of the problem.
- **Evidence-Based Troubleshooting** · Connected the Windows error, PowerShell account state, and Security event to the account lockout diagnosis.
- **Account Recovery** · Unlocked the user in Active Directory and verified that `LockedOut` changed from `True` to `False`.
- **User Communication** · Provided an acknowledgement, explained the identity-verification requirement, and requested a sign-in test after recovery.
- **Ticket Documentation** · Recorded troubleshooting actions and simulated user confirmation before resolving the request.

## Technical Notes

- PowerShell cmdlet and parameter names are case-insensitive. PascalCase improves readability but is not required for execution. This corrects the case-sensitivity statement in the recording.
- A lockout flag confirms the account state; it does not by itself prove what generated the failed attempts. Event 4740 identifies the caller computer, and further investigation is needed if lockouts recur.
- Set the ticket to In Progress when investigation starts. The recording acknowledges that this status change was missed initially.

## Potential Next Steps

- Investigate repeated lockouts caused by saved credentials or scheduled tasks.
- Practice password-expired and disabled-account tickets as separate scenarios.
- Capture a post-recovery Windows sign-in test alongside the directory check.
- Continue building a series of help desk tickets with clear customer updates and concise internal notes.

---

This lab is one of the hands-on projects I've completed to develop and demonstrate my skills in IT support, Active Directory, and service desk ticket management.

Feel free to connect with me on [LinkedIn](https://www.linkedin.com/in/nyasha-jiri-86a149334/), explore more of my IT projects and tutorials on my [YouTube Channel](https://youtube.com/@pingnyasha), or visit my [Portfolio Website](https://nyashajiri.com/).

**Built, tested, and documented by Nyasha Prince Jiri.**
