[Back to home](../README.md)

# Lab 3: OUs, Users and Security Groups

## Objective
Organise a domain with Organisational Units (OUs), create users and build groups using AGDLP.

## Business scenario
Vista Solutions Pty Ltd (fictional) needs staff organised by department, with access managed through groups.

## Prerequisites
- DC01 promoted to domain controller for `ad.vista.internal`
- CLIENT01 joined to the domain

## Key concepts

| Term | Meaning |
|---|---|
| OU | Container for organising objects, delegating admin and linking Group Policy |
| Security group | Used to grant access |
| Distribution group | Used for email lists, not access |
| Global group | Holds users who share a role |
| Domain Local group | Is given permission to a resource |

**AGDLP:** Accounts > Global groups > Domain Local groups > Permissions.

```mermaid
flowchart LR
    U["snguyen"] --> G["GG-Finance"] --> D["DL-FinanceShare-Modify"] --> P["Finance folder"]
```

## Step 1: Create the OUs
1. On DC01, open **Server Manager > Tools > Active Directory Users and Computers**.
2. Right-click `ad.vista.internal` > **New > Organizational Unit**, name it `Vista`, and keep accidental deletion protection ticked.
3. Inside `Vista`, create: `Head Office`, `IT`, `Finance`, `HR`, `Operations`, `Management`, `Groups`, `Computers`.

   <img src="screenshots/01-new-ou.png" alt="Creating organizational units" width="800">

## Step 2: Create the users
Right-click the department OU > **New > User**. Enter the name and logon name, set a temporary password and tick **User must change password at next logon**.

| Name | Logon name | OU |
|---|---|---|
| Sarah Nguyen | snguyen | Finance |
| Liam Carter | lcarter | HR |
| Priya Sharma | psharma | IT |

<img src="screenshots/02-new-user.png" alt="Creating a user with a password change at first logon" width="800">

## Step 3: Create the groups
Right-click `Groups` > **New > Group**, type **Security**.

| Group | Scope |
|---|---|
| GG-Finance | Global |
| GG-HR | Global |
| GG-IT | Global |
| DL-FinanceShare-Modify | Domain local |

<img src="screenshots/03-global-groups.png" alt="Creating the Global security groups" width="900">

## Step 4: Add members
1. Open `GG-Finance` > **Members > Add**, enter `snguyen`, **Check Names**, **OK**.
2. Add `lcarter` to `GG-HR` and `psharma` to `GG-IT`.
3. Open `DL-FinanceShare-Modify` > **Members > Add** > `GG-Finance`.


   <img src="screenshots/04-add-to-group.png" alt="Adding a user to a group" width="800">

   <img src="screenshots/05-sarah-membership.png" alt="Sarah Nguyen group membership and account" width="600">

## Step 5: Move the client computer
Open the default **Computers** container, right-click `CLIENT01` > **Move** > `Vista\Computers`.

<img src="screenshots/06-move-client01.png" alt="Moving CLIENT01 to the Computers OU" width="800">

## Testing and verification
Sign in to CLIENT01 as `VISTA\snguyen` and run:

```text
whoami
whoami /groups
```

Result: `vista\snguyen`, with both `VISTA\GG-Finance` and `VISTA\DL-FinanceShare-Modify` listed.

<img src="screenshots/07-sarah-sign-in.png" alt="Signing in as VISTA\snguyen" width="800">

<img src="screenshots/08-whoami-groups.png" alt="whoami /groups output" width="900">

## Troubleshooting

| Problem | Check |
|---|---|
| Password rejected when creating a user | Domain complexity and length rules |
| New group not listed | Sign out and back in to get a new token |
| Cannot sign in | Account enabled and unlocked, username, domain, client DNS |

## Lessons learned
- Manage access through groups, not individual users.
- Group changes apply at the next sign-in.

## Real-world relevance
Onboarding, role changes, password resets and offboarding are daily service desk work.
