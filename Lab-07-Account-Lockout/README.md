[Back to home](../README.md)

# Lab 6: Investigating an Account Lockout

## Objective
Find which computer is locking a user's account.

## Scenario
Liam Carter's account keeps locking (simulated by entering wrong passwords).

## Prerequisites
Lab 5: lockout threshold of 5 attempts.

## Steps
1. On DC01, in **Group Policy Management**, edit **Default Domain Controllers Policy**.
2. Go to **Computer Configuration > Policies > Windows Settings > Security Settings > Advanced Audit Policy Configuration > Audit Policies > Account Management** and enable **Success** for **Audit User Account Management**.

   *The first screenshot shows **Default Domain Policy** open. For this lab, make the change in **Default Domain Controllers Policy**.*

   <img src="screenshots/01-open-audit-policy.png" alt="Opening Advanced Audit Policy Configuration" width="900">

   <img src="screenshots/02-enable-audit.png" alt="Enabling Audit User Account Management" width="900">

<br>

3. Run `gpupdate /force`.

   <img src="screenshots/03-gpupdate.png" alt="gpupdate /force on DC01" width="500">

   <br>

4. On CLIENT01, enter a wrong password for `lcarter` until it locks.

   <img src="screenshots/04-account-locked.png" alt="Liam Carter locked out" width="800">

   <br>

5. On DC01, open **Event Viewer > Windows Logs > Security > Filter Current Log**, event ID `4740`.

   <img src="screenshots/05-security-log.png" alt="Event 4740 in the Security log" width="900">

<br>

## Result
Event 4740 on `DC01.ad.vista.internal`, 31/12/2026 5:44 PM AEDT: account `lcarter`, Caller Computer Name `CLIENT01`.

<img src="screenshots/06-event-4740.png" alt="Event 4740 properties" width="650">

<br>

### Reading the event

| Field | Value | Meaning |
|---|---|---|
| Account locked | `lcarter` | Who is affected |
| Caller Computer Name | `CLIENT01` | Where the bad passwords came from |
| Time | 5:44 PM AEDT (06:44 UTC in the XML) | What to match other logs against |

The `SYSTEM` / `DC01$` subject is the domain controller applying the lockout.

## Finding the cause on the caller computer
Event 4740 shows **where**, not why. On CLIENT01, look for something still using an old password:

- **Credential Manager > Windows Credentials:** saved passwords
- Mapped drives connected with different credentials
- **Task Scheduler** and `services.msc`: anything running as `lcarter`
- Other signed-in or disconnected sessions
- **Event Viewer > Security**, event `4625` (failed sign-in). Check the Logon Type:

| Logon Type | Meaning |
|---|---|
| 2 | At the keyboard |
| 3 | Network |
| 4 | Scheduled task |
| 5 | Service |
| 10 | Remote Desktop |

In this lab, the cause was the wrong passwords typed on purpose. In a real ticket, also ask about phones and other devices with saved work credentials.

## Resolution
Remove or update the old credential, verify the user's identity, unlock the account, then confirm it stays unlocked.

## Lesson learned
Unlocking without finding the source means the ticket comes back.

## Interview summary
"I check event 4740 on the domain controller for the source computer, then look there for stored credentials or services using an old password, before closing the ticket."
