[Back to home](../README.md)

# Lab 9: Hybrid Identity with Microsoft Entra Cloud Sync

## Objective
Sync selected on-premises users and groups to Microsoft Entra ID, license them and sign in to Microsoft 365.

## Scenario
Staff at Vista Solutions Pty Ltd need one identity for the office and the cloud.

> In this guide, `<tenant>` stands for the tenant's real name. It is blacked out in the screenshots.

## The idea in plain English
Until this lab, Sarah only existed in the office directory (**Active Directory on DC01**). Microsoft 365 has its own directory in the cloud (**Microsoft Entra ID**) and knows nothing about her.

You could create a second Sarah by hand, but then she has two accounts and two passwords. **Cloud Sync** copies her from Active Directory to Entra ID and keeps the copy up to date. This is called **hybrid identity**.

Think of Active Directory as the **master record** and Entra ID as a **copy**. Changes go into the master.

```mermaid
flowchart LR
    AD["AD DS on DC01<br/>(master)"] --> Agent["Provisioning agent<br/>(courier)"] --> Entra["Microsoft Entra ID<br/>(copy)"] --> M365["Microsoft 365<br/>(sign in)"]
```

## Words you need

| Term | Simple meaning |
|---|---|
| Tenant | Your organisation's own space in Microsoft's cloud |
| Entra ID | The cloud directory of users and groups (formerly Azure AD) |
| UPN | The sign-in name in `name@domain` form |
| UPN suffix | The part after `@` |
| Provisioning agent | A small program on your server that links AD to Entra ID |
| gMSA | A service account whose password AD creates and changes itself |
| Password hash sync (PHS) | Lets cloud sign-in accept the AD password without sending the password itself |
| Scoping filter | The rule for which objects are synced |
| Provisioning | Creating or updating the cloud copy |
| Quarantine | Sync is held back because something is repeatedly failing |

## Prerequisites
- Microsoft 365 tenant with free licences
- A Global or Hybrid Identity Administrator account (cloud account, not a guest)
- Domain Administrator credentials
- DC01 running and able to reach the internet

---

## Step 0: Check before you change anything
**Why:** syncing into a tenant that already has matching accounts or another sync tool can cause conflicts.

1. In **Entra ID > Entra Connect**, confirm no sync is already configured.
2. In **Users**, search for `Sarah Nguyen` and `Priya Sharma`. No matching account should exist.
3. In **Conditional Access**, check who the MFA pilot policy includes. It should not include the lab users, so an MFA prompt does not confuse the sign-in test.

## Step 1: Add a sign-in suffix the cloud accepts
**Why:** `ad.vista.internal` is a private name. Microsoft cannot verify that you own it, so it cannot be used to sign in to the cloud. Every tenant already has `<tenant>.onmicrosoft.com`.

1. On DC01, open **Server Manager > Tools > Active Directory Domains and Trusts**.
2. Right-click the **top item** in the left pane (not the domain) > **Properties**.
3. Type `<tenant>.onmicrosoft.com`, click **Add**, then **OK**.

<img src="screenshots/01-add-upn-suffix.png" alt="Adding the UPN suffix" width="900">

**What this does:** it only adds a choice to a drop-down list. No user has changed yet.

## Step 2: Change the two users' sign-in name
**Why:** the cloud account takes its sign-in name from the UPN, so both need the new suffix.

1. Open **Active Directory Users and Computers**.
2. Open Sarah's properties > **Account** tab.
3. Next to **User logon name**, choose `@<tenant>.onmicrosoft.com` and click **OK**.
4. Repeat for Priya.

<img src="screenshots/02-change-user-suffix.png" alt="Changing the sign-in suffix for Sarah and Priya" width="800">

**Good to know:** `VISTA\snguyen` still works on office PCs, because the older logon name is unchanged.

## Step 3: Let the server's browser show the sign-in window
**Why:** Windows Server locks down its browser (IE Enhanced Security Configuration), which can block the installer's sign-in.

1. **Server Manager > Local Server > IE Enhanced Security Configuration**.
2. Set **Administrators** to **Off**.

<img src="screenshots/03-ie-esc-off.png" alt="Turning off IE Enhanced Security for Administrators" width="900">

Turn it back **On** after Step 5. It protects the server.

## Step 4: Download the provisioning agent
**Why:** Entra ID cannot reach into your private network. The agent runs inside it and makes the connection outwards.

1. On DC01, sign in to the Entra admin center.
2. Go to **Entra ID > Entra Connect > Cloud sync > Agents**.
3. Click **Download on-premises agent > Accept terms & download**.

<img src="screenshots/04-download-agent.png" alt="Downloading the provisioning agent" width="900">

## Step 5: Install and configure the agent
**Why:** this connects your two directories. It does not sync anyone yet.

1. Run the installer. Choose the Microsoft Entra Cloud Sync option if asked.
2. Sign in with your cloud administrator account.
3. Choose **Create gMSA** and enter `VISTA\Administrator`. This is used to create the service account, which then runs the agent.

<img src="screenshots/05-create-gmsa.png" alt="Creating the gMSA" width="600">

<br>

4. Check that `ad.vista.internal` is listed under configured domains, then **Next**.

<img src="screenshots/06-connect-ad.png" alt="Connecting Active Directory" width="900">

<br>

5. Review the summary and click **Confirm**.

<img src="screenshots/07-confirm-agent.png" alt="Confirming the agent settings" width="600">

<br>

6. Wait for the completion message, then **Exit**.

<img src="screenshots/08-agent-installed.png" alt="Agent installation complete" width="600">

<br>

7. Refresh the **Agents** page. DC01 should show **active**.

<img src="screenshots/09-agent-active.png" alt="DC01 agent showing active" width="700">

**If it is not active:** check the services in the Troubleshooting section before continuing.

<br>

## Step 6: Create the sync configuration
**Why:** the agent is the link. The configuration says what travels over it, and in which direction.

1. Go to **Cloud sync > Configurations > New configuration > AD to Microsoft Entra ID sync**.

<img src="screenshots/10-new-configuration.png" alt="Starting a new AD to Entra ID configuration" width="900">

<br>

2. Select `ad.vista.internal`, tick **Enable password hash sync**, then **Create**.

<img src="screenshots/11-enable-phs.png" alt="Selecting the domain and password hash sync" width="700">

<br>

3. The **Get started** page opens. The configuration is **not running yet**.

<img src="screenshots/12-get-started.png" alt="Configuration Get started page" width="700">

**About password hash sync:** AD stores a scrambled form of each password (a hash). The agent scrambles it further before sending it. The plain password is never sent.

## Step 7: Choose what to sync
**Why:** without a filter, everything in the domain is in scope, including service and test accounts.

1. Open **Scoping filters** > **Sync selected organizational units**.
2. Add each of these, then **Save**:

```text
OU=Finance,OU=Vista,DC=ad,DC=vista,DC=internal
OU=IT,OU=Vista,DC=ad,DC=vista,DC=internal
OU=Groups,OU=Vista,DC=ad,DC=vista,DC=internal
```

<img src="screenshots/13-scoping-filters.png" alt="OU scoping filters" width="900">

**Reading these lines:** this is a **distinguished name**, the full address of an object. Read it from right to left: domain `ad.vista.internal`, then OU `Vista`, then OU `Finance`.

## Step 8: Test with one user
**Why:** if something is wrong, it is better to find out with one account than with all of them.

1. Open **Provision on demand**.
2. Enter Sarah's distinguished name and click **Provision**.

```text
CN=Sarah Nguyen,OU=Finance,OU=Vista,DC=ad,DC=vista,DC=internal
```

<img src="screenshots/14-provision-on-demand.png" alt="Provision on demand for Sarah" width="900">

<br>

3. Open **View details** to see what was sent.

<img src="screenshots/15-attributes-created.png" alt="Attributes sent for Sarah" width="900">

<br>

4. All three stages should show **Success**.

<img src="screenshots/16-provision-success.png" alt="Three successful provisioning stages" width="700">

<br>

| Stage | Question it answers |
|---|---|
| Import user | Can the agent read her from AD? |
| Determine if user is in scope | Is she inside a selected OU? |
| Perform action | Was the cloud account created or updated? |

<br>

5. In **Users**, Sarah shows **On-premises sync enabled: Yes**.

<img src="screenshots/17-sarah-synced.png" alt="Sarah shown as synced from on-premises" width="900">

## Step 9: Review and enable
**Why:** on-demand provisioning handled one user. Enabling starts automatic, repeating sync.

1. Click **Review and enable**.
2. Check the domain, password hash sync, and the three OUs.
3. Click **Enable configuration**.

<img src="screenshots/18-review-enable.png" alt="Review and enable the configuration" width="900">

**Accidental deletion protection** stops a sync that would delete more objects than the threshold. The threshold here is `500`. In a small lab a lower number would give a more useful warning.

## Step 10: Check the results
Allow a few minutes for the first cycle.

1. In **Users**, filter on **On-premises sync enabled = Yes**. Sarah and Priya appear.

<img src="screenshots/19-synced-users.png" alt="Synced users in Entra ID" width="900">

<br>

2. In **Groups**, filter on **Source: Windows Server AD**.

<img src="screenshots/20-synced-groups.png" alt="Synced groups in Entra ID" width="900">

<br>

3. Compare with AD. The same four groups are in `Vista\Groups`.

<img src="screenshots/21-ad-groups.png" alt="The same groups in Active Directory" width="700">

<br>

4. The configuration **Overview** shows **Healthy** with one agent enabled.

<img src="screenshots/22-configuration-healthy.png" alt="Configuration status Healthy" width="800">

**Why Liam is not there:** his account is outside the selected OUs after the Lab 7 offboarding. The `GG-HR` group still synced because it is in `Groups`.

## Step 11: Assign a location and licence
**Why:** syncing creates an account, but does not give it any Microsoft 365 apps. A licence does that, and Microsoft needs a usage location first.

1. In the **Microsoft 365 admin center**, go to **Users > Active users** and select Sarah.
2. Set the location to **Australia**.
3. Under **Licenses and apps**, assign a licence. Repeat for Priya.

The screenshot shows Sarah's synced account and her `GG-Finance` membership.

<img src="screenshots/23-m365-user.png" alt="Sarah in the Microsoft 365 admin centre" width="900">

## Step 12: Test sign-in
1. Open a private browser window and go to `office.com`.
2. Sign in as `snguyen@<tenant>.onmicrosoft.com` with her **AD password**.

<img src="screenshots/24-sarah-sign-in.png" alt="Sarah signed in to her Microsoft account" width="900">

This proves the whole chain: AD account, agent, sync, password hash and cloud sign-in.

---

## Troubleshooting: provisioning quarantined
**Symptom:** errors `HybridIdentityServiceNoActiveAgents` or `NoActiveConnector`.

**Cause:** the laptop hosting DC01 slept, so the agent lost its connection.

**Fix:**
1. Wake the host.
2. On DC01, run `services.msc`. **Microsoft Azure AD Connect Provisioning Agent** should be **Running**.

<img src="screenshots/25-agent-service.png" alt="Provisioning agent services on DC01" width="900">

3. Confirm the agent shows **active** on the Agents page.
4. In the configuration, click **Restart provisioning**.

**Prevention:** stop the host sleeping. In production, run more than one agent.

## Where do I make a change?

| Task | Where |
|---|---|
| Rename a synced user, or change their department | Active Directory |
| Reset a synced user's password | Active Directory |
| Disable a leaver | Active Directory |
| Assign a Microsoft 365 licence | Microsoft 365 admin center |

## Check your understanding

<details>
<summary>Why add a UPN suffix?</summary>

The private domain cannot be verified by Microsoft, so users need a suffix the tenant accepts.
</details>

<details>
<summary>What is the difference between the agent and the configuration?</summary>

The agent is the connection. The configuration decides what is synced over it.
</details>

<details>
<summary>A new user has not appeared in the cloud. What do you check?</summary>

Is the user in a selected OU, is the configuration enabled, is the agent active, and what do the provisioning logs say?
</details>

## Lessons learned
- Pilot with a few users and scoped OUs.
- Make changes to synced users in AD, not in the cloud.
- The plaintext password is never sent to the cloud.

## Security notes
A server running the agent is highly sensitive, because controlling it can affect cloud accounts. This lab installs it on a domain controller to save resources. Keep tenant names, IDs and IP addresses out of screenshots.
