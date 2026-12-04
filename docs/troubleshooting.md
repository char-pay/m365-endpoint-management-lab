### Firewall compliance setting reported error 2016345612

**Symptom:** After a compliance policy requiring the firewall was assigned, the Firewall setting showed an Error status (`2016345612`, SyncML 500), although the firewall was enabled on the VM.

**Cause:** Not determined. No screenshot was captured. See [*device management*](device-management.md#applying-the-firewall-compliance-policy).

**Resolution:** None applied. The status changed to compliant on its own after some time.


### Control Panel restriction persisted after policy unassignment

**Symptom:** After removing the group assignment from `WIN-Test-DisableControlPanel`, Control Panel and Settings stayed blocked on the VM. The policy's assignment report showed zero assignments, and device syncs reported no policy updates, including after several syncs over a longer period.

**Cause:** Not determined. The setting is user-scoped, and the `NoControlPanel` registry value was absent from HKCU after removal. The two changes below were made close together, so it can't be said whether the unassignment would have taken effect given more time. See [device management](device-management.md#removing-the-policy).

**Resolution:** A second policy (`Reverse-DisableControlPanel`) was created to explicitly set the restriction to Disabled and assigned to the same device group. After a sync, access returned. Both policies were then deleted and access remained restored.


### Win32 App deployment failure (7-Zip) error 0x87D1041C

See [*7-Zip deployment*](app-deployment.md#install-configuration).

This failure was induced deliberately, by setting the detection path to the 32-bit location, to observe how Intune reports a detection failure.

**Symptom:** Although 7-Zip was physically installed, the client was notified that the Intune software distribution failed, and the Intune Client Apps dashboard showed 1 "Failed" status with the error:
> The application was not detected after installation completed successfully (0x87D1041C)

**Cause:** The detection rule pointed to `C:\Program Files (x86)\7-Zip\`, but the 64-bit installer places files in `C:\Program Files\7-Zip\`. The install succeeded, but Intune couldn't find `7zFM.exe` at the configured path, so it reported failure. The file name in the rule was correct.

**Resolution:** The detection rule was updated to the correct directory (`C:\Program Files\7-Zip\`) and the device was re-synced. After ~10 minutes the dashboard showed "Installed" instead of "Failed".