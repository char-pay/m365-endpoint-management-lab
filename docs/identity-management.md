# Identity Management

## Microsoft Entra ID
Used the default Microsoft Entra ID tenant provisioned during the Intune trial signup to simulate an organisation's cloud directory.

Configured user accounts and security groups for employees and IT support staff,

## User Accounts
Created 3 test employee accounts

![User accounts](../screenshots/identity-management/user-accounts.png)

## Security Groups
Groups created
|Group|Purpose| Members |
| -| -| - |
|`SG-Employees`| Contains employee user accounts| Alex Morgan (amorgan@sampleitlab.onmicrosoft.com), Taylor Brooks (tbrooks@sampleitlab.onmicrosoft.com)|
|`SG-IT-Support`| Contains IT support staff user accounts| Jordan Carter (jcarter@sampleitlab.onmicrosoft.com) |
|`SG-Win-Test-Devices`| Used later in [Device Management](../docs/device-management.md)| None yet, later includes the Windows 11 VM device |

<br>

![Security Groups](../screenshots/identity-management/security-groups.png)

## Licence Assignment
Assigned Intune Plan 1 and Entra ID P2 licences to Alex Morgan user. Entra ID P1/2 is necessary to set up MDM Auto-Enrollment on Intune.

![Alex M user licences](../screenshots/identity-management/alex-m-licences.png)

## Account Administration
Password reset performed for Alex Morgan user as auto-generated password was not saved. This was necessary to login as Alex for testing.

## Access Management
User Jordan Carter was assigned the built-in **Helpdesk Administrator** role to demonstrate role-based access management.

Signed in to the Microsoft Entra admin center as Jordan and performed a password reset for the Taylor Brooks user.

![Taylor B password reset by Jordan C](../screenshots/identity-management/jordan-helpdesk-pw-reset.png)

Removed the Helpdesk Administrator role from Jordan after testing.

## User Offboarding
Simulated the offboarding of user Taylor Brooks by:

- Disabling the user account.
- Revoking active sign-in sessions.
- Removing the user from assigned security groups.
- Removing any assigned licences.

Verified that the account was disabled and that a new sign-in attempt was unsuccessful.

![Taylor B account disabled](../screenshots/identity-management/taylor-user-disabled.png)