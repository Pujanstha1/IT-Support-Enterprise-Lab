[Back to home](../README.md)

# Lab 6: Eight Common Group Policy Settings

## Objective
Apply common workplace policies with Group Policy and test each one.

## Policies

| # | Policy | GPO | Linked to | Type |
|---|---|---|---|---|
| 1 | [Company wallpaper](#1-company-wallpaper) | `GPO-Wallpaper` | `Vista` | User |
| 2 | [Block Control Panel and Settings](#2-block-control-panel-and-settings) | `GPO-Block_ControlPanel` | `Vista\Finance` | User |
| 3 | [Block Command Prompt](#3-block-command-prompt) | `GPO-Block-CMD` | `Vista\Finance` | User |
| 4 | [Automatic screen lock](#4-automatic-screen-lock) | `GPO-ScreenLock` | `Vista\Computers` | Computer |
| 5 | [Sign-in warning](#5-sign-in-warning) | `GPO-LogOnBanner` | `Vista\Computers` | Computer |
| 6 | [Block removable storage](#6-block-removable-storage) | `GPO-BLock-USB` | `Vista\Computers` | Computer |
| 7 | [Firewall rule for remote support](#7-firewall-rule-for-remote-support) | `GPO-Firewall-Support` | `Vista\Computers` | Computer |
| 8 | [IT staff as local administrators](#8-it-staff-as-local-administrators) | `GPO-LocalAdmins` | `Vista\Computers` | Computer |

## Before you start
- Confirm `CLIENT01` is in `Vista\Computers`, or policies 4 to 8 will not apply.
- On DC01, open **Group Policy Management**. For each policy, right-click the OU > **Create a GPO in this domain, and Link it here**, name it, then right-click it > **Edit**.
- Check applied policies with `gpresult /r` (user settings). For computer settings, run `gpresult /r /scope computer` in an elevated window.

## 1. Company wallpaper
**Why:** consistent branding.

1. Create `E:\Shares\Wallpaper` and copy in a picture named `vista.jpg`.
2. Share it as `Wallpaper` with **Authenticated Users: Read**.

<img src="screenshots/01-wallpaper-share.png" alt="Sharing the Wallpaper folder" width="900">

<br>

3. On the **Security** tab, give **Authenticated Users** **Read & execute**.

<img src="screenshots/02-wallpaper-ntfs.png" alt="NTFS permissions on the Wallpaper folder" width="900">

<br>

4. Create `GPO-Wallpaper` on the `Vista` OU.

<img src="screenshots/03-wallpaper-gpo.png" alt="Creating GPO-Wallpaper" width="700">

<br>

5. Go to **User Configuration > Policies > Administrative Templates > Desktop > Desktop** and open **Desktop Wallpaper**.

<img src="screenshots/04-wallpaper-editor.png" alt="Opening the Desktop Wallpaper setting" width="900">

<br>

6. Select **Enabled**, path `\\DC01\Wallpaper\vista.jpg`, style **Fill**.

<img src="screenshots/05-wallpaper-setting.png" alt="Desktop Wallpaper path and style" width="500">

<br>

**Desktop Wallpaper** has been `Enabled`

<img src="screenshots/06-wallpaper-enabled.png" alt="Desktop Wallpaper enabled" width="700">

<br>

**Test:** sign in as `snguyen`, run `gpupdate /force`, then sign out and in. If the screen is black, open the path as that user to check the name and permissions.

<img src="screenshots/07-wallpaper-result.png" alt="Wallpaper applied for snguyen" width="800">

---

## 2. Block Control Panel and Settings
**Why:** stops standard users changing system settings.

1. Create the GPO on `Vista\Finance`.

<img src="screenshots/08-controlpanel-gpo.png" alt="Creating the Control Panel GPO" width="700">

<br>

2. Go to **User Configuration > Policies > Administrative Templates > Control Panel**.
3. Set **Prohibit access to Control Panel and PC settings** to **Enabled**.

<img src="screenshots/09-controlpanel-setting.png" alt="Prohibit access to Control Panel" width="900">

<br>

**Test:** sign in as `snguyen`, run `gpupdate /force`, sign out and in, then open Control Panel. It is blocked.

<img src="screenshots/10-controlpanel-blocked.png" alt="Control Panel blocked for snguyen" width="800">

<br>

`gpresult /r` lists the policy under User Settings.

<img src="screenshots/11-controlpanel-gpresult.png" alt="gpresult for snguyen" width="600">

<br>

**Scope check:** `psharma` is in the IT OU, so she can still open Settings and Control Panel.

<img src="screenshots/12-controlpanel-psharma.png" alt="Settings and Control Panel open for psharma" width="800">

---

## 3. Block Command Prompt
**Why:** limits what standard users can run.

1. Create `GPO-Block-CMD` on `Vista\Finance`.

<img src="screenshots/13-cmd-gpo.png" alt="Creating GPO-Block-CMD" width="900">

<br>

2. Go to **User Configuration > Policies > Administrative Templates > System** and open **Prevent access to the command prompt**.

<img src="screenshots/14-cmd-editor.png" alt="Prevent access to the command prompt" width="900">

<br>

3. Select **Enabled**. Set **Disable the command prompt script processing also?** to **No**, so batch files and logon scripts still run.

<img src="screenshots/15-cmd-setting.png" alt="Command prompt setting enabled" width="500">

<br>

**Test:** sign in as `snguyen` and run `cmd`.

<img src="screenshots/16-cmd-blocked.png" alt="Command prompt disabled for snguyen" width="800">

<br>


This is a basic restriction, not strong security, because PowerShell still opens. Application control, such as AppLocker, restricts what can run.

<br>

## 4. Automatic screen lock
**Why:** protects a PC left unattended. It applies to anyone who signs in on that PC.

1. Create `GPO-ScreenLock` on `Vista\Computers`.

<img src="screenshots/17-screenlock-gpo.png" alt="Creating GPO-ScreenLock" width="700">

<br>

2. Go to **Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > Security Options**.
3. Define **Interactive logon: Machine inactivity limit** as `60` seconds for testing.

<img src="screenshots/18-screenlock-setting.png" alt="Machine inactivity limit set to 60 seconds" width="900">

<br>

**Test:** run `gpupdate /force` as administrator, restart, sign in as `snguyen` and wait. The screen locked after one minute.

<img src="screenshots/19-screenlock-gpresult.png" alt="GPO-ScreenLock applied" width="600">

After testing, raise the limit to `600` seconds (10 minutes).

---

## 5. Sign-in warning
**Why:** tells users before sign-in that use is restricted and may be monitored.

1. Create `GPO-LogOnBanner` on `Vista\Computers`.

<img src="screenshots/20-banner-gpo.png" alt="Creating the sign-in warning GPO" width="700">

<br>

2. In **Security Options**, define **Interactive logon: Message title** as `Authorized Use Only`.
3. Define **Interactive logon: Message text**:

```text
This computer is the property of Vista Solutions.
Access is for authorised users only. Activity may be monitored.
```

<img src="screenshots/21-banner-setting.png" alt="Message title and text" width="900">

<br>

**Test:** run `gpupdate /force` as administrator and restart. The warning appears before sign-in.

<img src="screenshots/22-banner-result.png" alt="Sign-in warning on CLIENT01" width="800">

<br>

**Command Prompt** > `gpresult /r /scope computer`
The command **gpresult /r /scope computer** displays a summary of all Computer Configuration `Group Policy Objects (GPOs)` currently applied to the Windows machine.
Here is what each part of the command stands for:
-  **gpresult —** Group Policy Result (a built-in Windows command-line tool that shows which Group Policies are active on a computer or user account, and helps troubleshoot why a policy did or didn't apply).
- **/r — Resultant Set of Policy (RSoP) summary data** (prints a clean, readable summary directly in the Command Prompt window instead of exporting a full HTML or XML report).

- **/scope computer —** Filters the output to show only Computer-level settings (policies applied to the machine itself at startup/refresh) and hides User-level settings (which would be /scope user).

<img src="screenshots/23-banner-gpresult.png" alt="gpresult showing the banner GPO" width="600">


---

## 6. Block removable storage
**Why:** reduces data copying and malware risk.

1. Create `GPO-BLock-USB` on `Vista\Computers`.

<img src="screenshots/24-usb-gpo.png" alt="Creating the USB block GPO" width="700">

<br>

2. Go to **Computer Configuration > Policies > Administrative Templates > System > Removable Storage Access**.
3. Enable **All Removable Storage classes: Deny all access**.

<img src="screenshots/25-usb-setting.png" alt="Deny all removable storage access" width="900">

<br>

**Test:** run `gpupdate /force` and restart. Connect a USB device through **VM > Removable Devices** (this test used an Android phone).

<img src="screenshots/26-usb-connect.png" alt="Connecting a phone to CLIENT01" width="800">

<br>

Opening it is denied.

<img src="screenshots/27-usb-denied.png" alt="Access to the phone denied" width="800">

<br>

<img src="screenshots/28-usb-gpresult.png" alt="gpresult showing the USB GPO" width="700">

This policy also blocks CD/DVD access. Disable the GPO link temporarily if you need to run an installer from a virtual disc.

---

## 7. Firewall rule for remote support
**Why:** lets support run `query user` remotely with the firewall on. This fixes the Lab 7 problem through policy.

1. On CLIENT01, untick the manual **File and Printer Sharing** and **Remote Service Management** exceptions, so only the GPO is tested.

<img src="screenshots/29-firewall-before.png" alt="Firewall exceptions unticked before the test" width="800">

<br>

2. Create `GPO-Firewall-Support` on `Vista\Computers`.

<img src="screenshots/30-firewall-gpo.png" alt="Creating GPO-Firewall-Support" width="700">

<br>

3. Go to **Computer Configuration > Policies > Windows Settings > Security Settings > Windows Defender Firewall with Advanced Security > Inbound Rules**.

<img src="screenshots/31-firewall-editor.png" alt="Opening Inbound Rules" width="900">

<br>

4. **New Rule > Predefined > File and Printer Sharing**, keep the rules ticked and **Allow the connection**.

<img src="screenshots/32-firewall-rule-type.png" alt="Predefined File and Printer Sharing rule" width="700">

<img src="screenshots/33-firewall-rules.png" alt="Rules to create" width="600">

<img src="screenshots/34-firewall-allow.png" alt="Allow the connection" width="600">

<br>

5. Select the new rules > **Properties > Advanced** and tick **Domain** only.

*The screenshot below shows the rules with Profile `All`, as first created.*

<img src="screenshots/35-firewall-created.png" alt="Inbound rules created" width="900">

**Test:** on CLIENT01, run `gpupdate /force` and sign in as `snguyen`. On DC01:

```text
query user /server:CLIENT01
```

Sarah's session is listed. If error 1722 appears, check that `gpresult` shows `GPO-Firewall-Support`.

<img src="screenshots/36-firewall-result.png" alt="query user succeeds from DC01" width="700">

---

## 8. IT staff as local administrators
**Why:** IT can administer workstations without Domain Admin accounts (least privilege).

1. Create `GPO-LocalAdmins` on `Vista\Computers`.

<img src="screenshots/37-localadmins-gpo.png" alt="Creating GPO-LocalAdmins" width="900">

<br>

2. Go to **Computer Configuration > Preferences > Control Panel Settings > Local Users and Groups > New > Local Group**.

<img src="screenshots/38-localadmins-menu.png" alt="Adding a Local Group preference" width="900">

<br>

3. Action **Update**, group **Administrators (built-in)**, add `VISTA\GG-IT`. Leave both **Delete all member** boxes unticked.

<img src="screenshots/39-localadmins-setting.png" alt="Adding GG-IT to Administrators" width="900">

**Test:** run `gpupdate /force`, restart and sign in as `psharma`. In PowerShell run as administrator:

```powershell
Get-LocalGroupMember Administrators
```

<img src="screenshots/40-localadmins-psharma.png" alt="GG-IT in the local Administrators group" width="700">

<br>

As `snguyen`, running PowerShell as administrator asks for admin credentials.

<img src="screenshots/41-localadmins-snguyen.png" alt="snguyen prompted for admin credentials" width="800">

In real organisations, technicians usually use a separate admin account, such as `adm-psharma`.

## Lessons learned
- User policies follow the user's OU. Computer policies follow the computer's OU.
- Test who should be affected and who should not.
- Use `gpresult` to confirm a policy applied.
