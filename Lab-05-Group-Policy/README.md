[Back to home](../README.md)

# Lab 5: Group Policy (Drive Mapping and Account Lockout)

## Objective
Map a department drive automatically and lock accounts after repeated wrong passwords.

## Business scenario
Vista Solutions Pty Ltd (fictional) wants Finance staff to get an `S: drive` without manual setup, and wants to slow down password guessing.

## Prerequisites
Labs 2 to 4 completed: domain, `Vista\Finance` OU, users and the `\\DC01\Finance` share.

## Key concepts

| Term | Meaning |
|---|---|
| GPO | A set of configuration settings |
| Link | Applies a GPO to a site, domain or OU |
| Processing order | Local, Site, Domain, OU (LSDOU). Later settings usually win; Enforced links and blocked inheritance change this |
| User settings | Follow the user object's OU |
| Computer settings | Follow the computer object's OU |

## Task A: Map the S: drive
1. On DC01, open **Group Policy Management**.
2. Expand **Forest > Domains > ad.vista.internal > Vista**.
3. Right-click **Finance** > **Create a GPO in this domain, and Link it here**: `GPO-Finance-DriveMap`.

   <img src="screenshots/01-create-gpo.png" alt="Creating and linking GPO-Finance-DriveMap" width="900">

4. Right-click the GPO > **Edit**.
5. Go to **User Configuration > Preferences > Windows Settings > Drive Maps**.

   <img src="screenshots/02-drive-maps.png" alt="Editing the GPO and opening Drive Maps" width="900">

6. **New > Mapped Drive**: Action **Update**, Location `\\DC01\Finance`, **Reconnect** ticked, Label `Finance`, Drive **S:**.

   <img src="screenshots/03-mapped-drive.png" alt="Mapped drive properties" width="450">

## Task B: Account lockout policy
1. Right-click **Default Domain Policy** > **Edit**.
2. Go to **Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies > Account Lockout Policy**.

| Setting | Value |
|---|---|
| Account lockout threshold | 5 attempts |
| Account lockout duration | 15 minutes |
| Reset lockout counter after | 15 minutes |

Domain account password and lockout settings must be applied at domain level.

<img src="screenshots/04-lockout-policy.png" alt="Account lockout policy values" width="900">

## Testing and verification
1. On DC01: `gpupdate /force`, then `net accounts` to check the lockout values.
2. On CLIENT01 as `snguyen`: `gpupdate /force`, sign out and in, then check for **S:**.
3. Run `gpresult /r`.
4. Enter a wrong password for `lcarter` until the account locks.
5. On DC01: **ADUC > Vista > HR > Liam Carter > Properties > Account > Unlock account**.
6. Sign in as Liam.

**Results**
- The S: drive appeared for Sarah.

  <img src="screenshots/05-s-drive.png" alt="S: drive mapped for snguyen" width="800">

**Group Policy results on DC01:** this `gpresult /r` output is for `VISTA\Administrator` and shows Default Domain Policy applied.

<img src="screenshots/06-gpresult-dc01.png" alt="gpresult /r on DC01" width="700">

<br>

**Group Policy results on user snguyen:** this `gpresult /r` output is for `VISTA\Administrator` and shows Default Domain Policy applied.
<img src="screenshots/07-gpresult-dsnguyen01.png" alt="gpresult /r on DC01" width="700">

- Liam's account locked, was unlocked, and he could sign in again.

  <img src="screenshots/07-account-locked.png" alt="Account locked message" width="800">

  <img src="screenshots/08-unlock-account.png" alt="Unlocking Liam Carter" width="450">

  <img src="screenshots/09-liam-sign-in.png" alt="Liam signing in again" width="800">

## Troubleshooting

| Problem | Check |
|---|---|
| GPO not listed | Link location, user's OU, security filtering |
| GPO applied but no S: drive | Path, share and NTFS permissions, drive letter already in use |
| Changes not showing | `gpupdate /force`, then sign out and in |
| Account keeps locking | Saved old passwords on phones, mapped drives or services; Security event 4740 on the domain controller |

## Real-world relevance
Drive mapping problems and locked accounts are common service desk tickets. Verify the caller's identity before unlocking an account or resetting a password.
