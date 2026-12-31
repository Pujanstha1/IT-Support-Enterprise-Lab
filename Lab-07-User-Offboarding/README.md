[Back to home](../README.md)

# Lab 7: Offboarding a Departing User

## Objective
Remove a leaver's access safely while keeping the account for audit and retention.

## Ticket
"Liam Carter finishes today at 5 pm. Remove his access." (fictional)

## Steps
1. **Verify** the request and leaving time with HR.
2. **Record** group memberships: user Properties > **Member Of**.

   <img src="screenshots/01-record-groups.png" alt="Liam Carter group memberships" width="450">

<br>

3. **Disable:** right-click user > **Disable Account**.

   <img src="screenshots/02-account-disabled.png" alt="Account is disabled" width="450">

<br>

4. **Reset password:** right-click user > **Reset Password**.
5. **End sessions:** `query user /server:CLIENT01`, <br> then `logoff <ID> /server:CLIENT01`. Unsaved work is lost.

   <img src="screenshots/03-end-session.png" alt="query user and logoff from DC01" width="700">

<br>

6. **Remove role groups** (`GG-HR`). `Domain Users` remains as the primary group.

   <img src="screenshots/04-remove-group.png" alt="Removing Liam from GG-HR" width="600">

<br>

7. **Move** the account to `Vista\Disabled Users`.

   <img src="screenshots/05-move-ou.png" alt="Moving the account to Disabled Users" width="800">

<br>

8. **Cloud access** (if the user has it): block sign-in, revoke sessions, handle mailbox, OneDrive and licences.
9. **Recover** devices, then record what was done and when.

## Testing
Signing in as `lcarter` was refused with a message that the account is disabled.

<img src="screenshots/06-sign-in-refused.png" alt="Sign-in refused for a disabled account" width="800">

## Troubleshooting: error 1722, RPC server unavailable
- `query user /server:CLIENT01` failed although ping worked.
- It worked with the client firewall disabled, which points to the firewall.
- Turn the firewall back on and allow **File and Printer Sharing** on the **Domain** profile, then retest. In a business, deploy this rule by GPO, limited to management computers.

**Retest result:** with the firewall back on and **File and Printer Sharing** allowed on the **Domain** profile, `query user /server:CLIENT01` succeeded.

<img src="screenshots/07-firewall-on.png" alt="CLIENT01 firewall turned back on" width="800">

<img src="screenshots/08-retest.png" alt="query user succeeds after the fix" width="800">

## Lessons learned
- Disable first; delete only after the retention period.
- A successful ping does not prove a service is reachable.
- Never leave a firewall off as a fix.
