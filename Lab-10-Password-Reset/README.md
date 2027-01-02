[Back to home](../README.md)

# Lab 10: Password Reset for a Hybrid User

**Ticket:** "Priya has forgotten her password." 

**Prerequisite:** Lab 9: Entra Cloud Sync with password hash sync.

## Objective

Reset a synced user's password in on-premises Active Directory and prove that the new password works in Microsoft 365.

## The idea in plain English

Priya has one identity that exists in two places:

```
 DC01 (Active Directory)  --- Cloud Sync agent --->  Microsoft Entra ID  --->  office.com
 the master copy              sends changes up        the cloud copy
```

- You change things on the **master copy** (AD).
- The sync copies them **up** to the cloud.
- In this lab nothing is copied back **down**.

So "reset Priya's Microsoft 365 password" really means "reset it in AD and let it sync".

## Terms

| Term | Meaning |
|---|---|
| Hybrid / synced user | Created in AD and copied to Entra ID |
| Source of authority | The place where changes must be made (here, AD) |
| Password hash sync (PHS) | Sends a protected hash of the password hash to Entra ID, never the password itself |
| Temporary password | A password with **User must change password at next logon** ticked |
| Password writeback | Sends cloud password changes back down to AD (not set up in this lab) |
| SSPR | Self-service password reset: users reset their own password |
| MFA | A second proof of identity, such as an authenticator app |

## Step 1: Verify the caller

Before touching the account, confirm the person is really Priya: call back on a known number, check with her manager, or follow the company's ID process.

**Why:** "I forgot my password" is a common way for attackers to take over an account.

## Step 2: Find the user and choose Reset Password

On DC01 open **Active Directory Users and Computers**, expand **ad.vista.internal > Vista > IT**, right-click **Priya Sharma** and select **Reset Password**.

<img src="screenshots/01-reset-password-menu.png" alt="Right-click menu on Priya Sharma with Reset Password selected" width="800">

## Step 3: Set the new password

1. Enter the new password twice. It must meet the domain password policy.
2. **For this cloud test, untick "User must change password at next logon".** See [why this matters](#why-the-ticked-box-stopped-the-sync).
3. Check **Account Lockout Status**. It shows *Unlocked* here. If it showed locked, tick **Unlock the user's account**.
4. Click **OK**.

<img src="screenshots/02-reset-password-dialog.png" alt="Reset Password dialog with the change-at-next-logon box unticked" width="480">

You should see this confirmation:

<img src="screenshots/03-password-changed.png" alt="Confirmation that the password for Priya Sharma has been changed" width="450">

**Note:** this only confirms that **AD** changed. It does not confirm that the cloud has the new password yet.

## Step 4: Wait for the sync

Wait about 2 to 5 minutes. Password hash sync runs on its own schedule, so there is nothing to click.

## Step 5: Test the sign-in

1. Open a **private / Incognito** browser window, so an old session or your admin account is not reused.
2. Go to `office.com` and sign in with Priya's cloud username (her UPN) and the new password.
3. Register MFA if prompted.

## Step 6: Check the sign-in log

1. Open the Entra admin centre with an admin account.
2. Go to **Users > Priya Sharma > Sign-in logs**. A new entry can take several minutes to appear.
3. Open the entry and read:

| Field | What it tells you |
|---|---|
| Status | Success, Failure or Interrupted. *Interrupted* often just means an extra step such as MFA was requested |
| Application | What she signed in to |
| Conditional Access | Whether an access policy applied, and its result |
| Failure reason | Why a sign-in failed, if it did |

<img src="screenshots/02-signinlog.png" alt="Priya Signin Logs" width="800">

## Result

Priya signed in to Microsoft 365 with the password reset in AD. With the box unticked it worked in about 5 minutes.

## Why the ticked box stopped the sync

**What happened:** with *User must change password at next logon* ticked, the new password still did not work at office.com after 30 minutes. Unticked, it worked in about 5 minutes.

**Reason:** a ticked box makes the password **temporary**, and password hash sync does not send temporary passwords by default. It was being skipped, not delayed, so waiting longer would not help.

```
Box ticked    ->  AD marks the password temporary  ->  not sent  ->  cloud keeps the old password
Box unticked  ->  normal password                  ->  sent      ->  new password works
```

**Why it is designed this way:** a temporary password is known to the help desk and is meant to be replaced. Unless the cloud is set up to force that change, syncing it could leave a help desk password working in Microsoft 365 indefinitely.


### What to do on a real ticket

| Situation | Approach |
|---|---|
| User has a domain-joined PC that can reach the DC | Set a temporary password with the box ticked. The user signs in to Windows and chooses their own. That new password is not temporary, so it syncs |
| User only uses Microsoft 365 and cannot reach the domain | They cannot complete the change on-premises. Follow company policy: for example a strong one-off password with the box unticked, passed on securely |
| Organisation wants users to do this themselves | Set up SSPR with password writeback |

## Why not reset it in the Microsoft 365 admin centre?

- AD is the source of authority for Priya.
- Without password writeback, a cloud reset does not update AD. It may be refused, or leave her with different passwords for Windows and Microsoft 365.
- The next password change in AD would overwrite the cloud password.

## Troubleshooting

| Symptom | Check |
|---|---|
| New password rejected in the cloud | Is *User must change password at next logon* ticked? In AD: user > **Properties > Account** |
| Old password still works in the cloud | Same box; then Cloud Sync status and agent health |
| No user's password syncs | Agent service running on the server, agent status *active* in Entra, password hash sync enabled |
| Account locked | AD lockout status (Lab 6) |
| Correct password, still blocked | Sign-in log failure reason, MFA and Conditional Access |

## Check yourself

1. Which copy of Priya's account is the master?
2. Why did the ticked box stop the new password reaching the cloud?
3. What does password writeback add?
4. Why test in a private window?

<details>
<summary>Answers</summary>

1. The one in on-premises AD.
2. It made the password temporary, which is not synced by default.
3. It sends cloud password changes back to AD.
4. So an existing session does not make the test look successful.
</details>
