# Device Management

## Microsoft Entra Join
Joined the Windows 11 VM to Microsoft Entra ID using the test employee account (Alex Morgan).

Verified the device appeared in Entra ID and that Alex could sign in to Windows using their organisation account.

![Device joined to Entra](../screenshots/device-management/entra-join-desktop.png)

## Intune Enrolment
Enrolled the Entra joined VM into Microsoft Intune for centralised management. 

The device was initially joined to Entra ID without Intune enrolment, as the automatic MDM enrolment scope had not been saved.
After configuring the MDM scope to include SG-Employees, the device was enrolled into Intune manually.

Verified that the device appeared in Intune and the device reported as compliant. 

![Connected to Entra and Intune](../screenshots/device-management/entra-and-intune-connected.png)


## Device configuration

### Configuration policy (Control Panel restriction)

Restricting Control Panel and Settings access with a configuration policy

Created `WIN-Test-DisableControlPanel` configuration policy using the Intune settings catalog and assigned it to `SG-Win-Test-Devices` security group.

![Control Panel policy configuration](../screenshots/device-management/control-panel-policy.png)
*Device configuration policy*

The policy initially showed no policies applied after syncing the device, and no devices assigned on the policy itself. Attempted log out/in again on the VM, and restarted the VM to no effect. Finally retrying the sync after waiting 10 minutes showed 1 of 1 policies applied, and 30+ minutes later the policy updated to show 1 successful assignment.

![Device assignment report](../screenshots/device-management/device-assignment-report.png)
*Policy assignment report*


### Verification

After syncing the VM, the policy reported a successful deployment and access to the Control Panel was blocked.

![Control Panel access restricted](../screenshots/device-management/control-panel-blocked.png)
*Control panel blocked on VM*


### Removing the policy

The group assignment (`SG-Win-Test-Devices`) was removed from the configuration policy. The policy's assignment report showed zero assignments, but Control Panel and Settings remained blocked on the VM, and device syncs reported no policy updates. Several syncs over a longer period did not change this.

A second policy was created to explicitly set the Control Panel restriction to Disabled (`Reverse-DisableControlPanel`) and assigned to the same device group. After syncing, access to Control Panel and Settings returned.

![Control Panel accessible again](../screenshots/device-management/control-panel-restored.png)
*Control Panel opening on the VM after the reversal policy applied*

Two changes were made close together, so it can't be determined whether the reversal policy was necessary or whether the original removal would have taken effect given more time.

### Scope of the setting

The setting is user-scoped in the Intune admin centre, although the policy was assigned to a device group. The assignment determines which devices receive the policy, while the setting applies to the signed-in user.

On the VM, the `NoControlPanel` value was absent from `HKCU\Software\Microsoft\Windows\CurrentVersion\Policies\Explorer`. An MDM diagnostic report listed the `ADMX_ControlPanel` settings, but did not make clear whether a value was currently applied. Local Group Policy showed the setting as Not configured, which is expected because Intune delivers settings through the MDM channel rather than local policy.

### Cleanup

Both policies were deleted, the original first and then the reversal policy. Control Panel and Settings remained accessible afterwards, and subsequent syncs reported no policy updates.

## Compliance policy 

A Compliance Policy was made and assigned to the `SG-Employees` group. The policy required the device to have its firewall enabled.

![Compliance Policy creation](../screenshots/device-management/compliance-policy.png)
*Compliance Policy creation*

The Alex Morgan user is a member of `SG-Employees` and is signed in on the guest VM, so the policy applies to the endpoint.

The policy showed up after signing out of the Alex account on the VM, however it is likely a timing coincidence.


### Compliance status

A default compliance policy was already present and reported the device as non-compliant, because no other compliance policy was assigned. Once the new policy reached the device, the default policy reported compliant.

![Default compliance policy](../screenshots/device-management/default-compliance.png)
*Default compliance policy*

### Applying the firewall compliance policy

The firewall setting initially reported an Error status (`2016345612`, SyncML 500) even though the firewall was enabled. The error cleared on its own after some time and the setting then reported compliant. A cause could not be determined. See [troubleshooting documentation](troubleshooting.md/#firewall-compliance-setting-reported-error-2016345612).

![Firewall compliant](../screenshots/device-management/firewall-compliant.png)
*Firewall setting compliant*

### Testing compliance

The Domain Firewall was turned off on the VM. After a sync and roughly 10 minutes, the setting reported non-compliant, and the device overview followed shortly after.

![Firewall non-compliant](../screenshots/device-management/device-not-compliant.png)
*Firewall setting non-compliant*

The firewall was then re-enabled and the device returned to compliant.

![Device compliant again](../screenshots/device-management/device-compliant-restored.png)
*Device compliant after re-enabling the firewall*

### Multiple compliance policies

With more than one compliance policy applied, the device's overall status is non-compliant if it fails any of them. The device passed the default policy but failed the firewall policy, and was reported non-compliant overall.

When the assignment was removed from the firewall policy, the device kept showing that policy with its last compliance result, and the overall status stayed compliant despite the Domain Firewall being off. Several syncs and a long wait did not change this. Different views (the policy's device list, the device overview and the Entra Compliant column) were in disagreement. After the assignment was restored, the device reported non-compliant straight after the next sync. Removing an assignment was therefore not a way to change a device's compliance state, and turning the firewall off while the policy was assigned was used instead.

## Conditional Access

A Conditional Access policy was created to block Alex's sign-in when the device is non-compliant, which gives the compliance policy an effect. Security defaults were turned off in the tenant beforehand.

![Security defaults disabled](../screenshots/device-management/sec-def-disabled.png)
*Security defaults disabled*

### Policy configuration

`CA-AllResources-RequireCompliantDevice`:

- **Users:** Alex Morgan included, administrator account excluded to avoid a lockout.
- **Target resources:** All resources. Selecting individual cloud apps wasn't available with the permissions in this tenant. Exchange Online wasn't usable as a target in any case, since the tenant has no mailboxes.
- **Grant:** Require device to be marked as compliant.
- **State:** Report-only initially.

![CA policy created](../screenshots/device-management/ca-policy.png)
*Conditional Access policy*

### Report-only test

With the Domain Firewall off and the device non-compliant, Alex could still open the Azure portal, as expected in report-only mode. The sign-in log showed the policy as `Report-only: Failure` on the entry's Report-only tab, while the Conditional Access column in the list showed `Not Applied`.

![Report-only failure](../screenshots/device-management/ca-report-only-failure.png)
*Report-only result in the sign-in log*

### Enforcement

The policy was switched to On. Signing in to the Azure portal as Alex on the non-compliant VM was blocked with error 53000. The user was redirected to the Company Portal, which listed the failing requirement (firewall must be enabled).

![Sign-in blocked](../screenshots/device-management/ca-signin-blocked.png)
*Blocked sign-in in the log*

![Company Portal noncompliance page](../screenshots/device-management/ca-azure-blocked.png)
*Company Portal listing the failing compliance requirement*

Other background sign-ins for Alex (Edge sync, OneDrive, Exchange services) also failed during this period, which fits a policy applied to all resources.

### Recovery

The firewall was re-enabled and the device returned to compliant. Signing in to the Azure portal as Alex in a fresh private window then succeeded.

![Access restored](../screenshots/device-management/ca-access-back.png)
*Alex signed in to the Azure portal after the device was compliant again*

The log entry for this sign-in appeared well after the sign-in itself. Sign-in logs and compliance status both lagged behind changes on the device, so each test step needed a wait before the result was reliable.

### Cleanup

The assignment was removed from the firewall compliance policy, and then the policy was deleted. The Conditional Access policy was then permanently deleted.