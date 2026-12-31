[Back to home](../README.md)

# Lab 4: File Share and NTFS Permissions

## Objective
Create a data volume, share a Finance folder and restrict it to Finance staff.

## Business scenario
Finance staff at Vista Solutions Pty Ltd (fictional) need to edit shared files. Other staff must not open them.

## Prerequisites
- Lab 3 completed (`GG-Finance` is a member of `DL-FinanceShare-Modify`)
- A snapshot of DC01, taken before changing its disk

## Key concepts

| Permission | Applies to |
|---|---|
| Share | Access over the network only |
| NTFS | Network and local access |

Over the network both apply, and the more restrictive result wins.<br>

For this lab, we can either create a folder inside **DC01** > `C:\Share\Finance` or Create a Disk Partition. Both shows the same working procedure. I have created a Disk Partition which is an extra step:
## Step 1: Create the data volume
1. On DC01, press **Win + R**, run `diskmgmt.msc`.
2. Right-click **C:** > **Shrink Volume**, enter `1024` MB.

   <img src="screenshots/01-shrink-c.png" alt="Shrinking the C: drive" width="900">

3. Right-click the unallocated space > **New Simple Volume**.
4. Assign **E:**, format **NTFS**, label `Data`. If the DVD drive uses E:, change its letter first.

   <img src="screenshots/02-new-volume.png" alt="Creating the E: volume" width="900">

## Step 2: Create and share the folder
1. Create `E:\Shares\Finance`.
2. Right-click `Finance` > **Properties > Sharing > Advanced Sharing**.
3. Tick **Share this folder**, share name `Finance`.
4. **Permissions:** remove **Everyone**, add **Authenticated Users**, allow **Change** and **Read**.

   *In this run, the share was first built at `C:\Shares\Finance`. This illustration was captured on a separate Windows 11 machine.*

   <img src="screenshots/03-share-permissions.png" alt="Share permissions for Finance" width="700">

## Step 3: Set NTFS permissions
1. **Security > Advanced > Disable inheritance > Convert**.

   *Illustration captured on a separate Windows 11 machine.*

   <img src="screenshots/04-disable-inheritance.png" alt="Disabling inheritance" width="800">

2. Remove the **Users** entries. Keep **SYSTEM** and **Administrators**.
3. **Add** > **Select a principal** > `DL-FinanceShare-Modify`, allow **Modify**.

   <img src="screenshots/05-add-dl-group.png" alt="Adding the Domain Local group with Modify" width="800">

4. Apply.

   <img src="screenshots/06-ntfs-result.png" alt="Final NTFS permissions" width="800">

## Step 4: Test from CLIENT01

| User | Action | Expected |
|---|---|---|
| snguyen | Open `\\DC01\Finance`, create, edit and delete a file | Allowed |
| lcarter | Open `\\DC01\Finance` | Access denied |
| lcarter | Open `\\DC01\E$` | Credential prompt or access denied |

Sign in as **VISTA\snguyen** and access `\\DC01\Finance`:
<img src="screenshots/07-sarah-allowed.png" alt="Sarah creating a file in the Finance share" width="700">

Sign in as **VISTA\lcarter** and access `\\DC01\Finance`:
<img src="screenshots/08-finance-denied.png" alt="Access to Finance denied" width="700">

The `Finance` share name is still visible to Liam when browsing `\\DC01`. Seeing a share is not the same as having access.

*The test was repeated with a second share, `Finance2`, on the `E:` drive: Sarah creates a file, and a user outside Finance (Liam Carter in this case) is denied.*

<img src="screenshots/09-shares-list.png" alt="Shares on DC01" width="700">

<img src="screenshots/10-finance2-allowed.png" alt="Sarah's file in Finance2" width="700">


<br>

*User outside Finance (Liam Carter in this case) is denied.*
<img src="screenshots/11-finance2-denied.png" alt="Access to Finance2 denied" width="700">

## Troubleshooting

| Problem | Check |
|---|---|
| Allowed user cannot open | Group membership, then sign out and back in |
| Can read but not save | Share needs Change, NTFS needs Modify |
| Unauthorised user can open | Inherited **Users** entries, and group membership |
| Share not found | Share name, DNS and SMB (TCP 445) |

## Lessons learned
- Set permissions on the folder, not the drive root.
- Grant access to groups, not users.
- Hiding a share with `$` is not security.

## Real-world relevance
"I can't access the shared drive" is a common ticket. Check the user's groups, then share and NTFS permissions. Businesses normally use a separate file server rather than a domain controller.
