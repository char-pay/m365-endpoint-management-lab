# Application Deployment

This documentation covers the deployment of *EarTrumpet* and *7-Zip* as applications on the test endpoint. The install behaviour was set to *System* for both apps.

## Deploying EarTrumpet
This app provides improved application media volume controls for Windows. Here it is deployed to devices in the `SG-Win-Test-Devices` group.

![EarTrumpet deployment details](../screenshots/app-deployment/eartrumpet-app.png)
*App deployment details on Intune*

Syncing the device showed 2 applications were offered despite only installing 1. No cause for this has been determined.

After a few minutes, the device received a notification confirming the software installed.

![EarTrumpet installed notification](../screenshots/app-deployment/eartrumpet-deployed.png)
*System notification confirming deployment*

### Testing the app

The app shows as installed and functions on the device.

![EarTrumpet installed](../screenshots/app-deployment/eartrumpet-installed.png)

## Deploying 7-Zip

### Creating Win32 package

Similarly to *EarTrumpet*, *7-Zip* is deployed to devices in the `SG-Win-Test-Devices` group.

*7-Zip* was installed as a Win32 package. To prepare the app, [Microsoft's guide](https://learn.microsoft.com/en-us/intune/app-management/deployment/create-win32-package) was followed.

1. *7-Zip* setup file was downloaded from the [official website](https://www.7-zip.org/)
2. The setup file was placed in a folder, and `IntuneWinAppUtil.exe` was run, targeting that folder
3. The resultant `.intunewin` file is uploaded to Intune as the Win32 app.


![7-Zip deployment details 1](../screenshots/app-deployment/7z-install-details1.png)
![7-Zip deployment details 2](../screenshots/app-deployment/7z-install-details2.png)
*7-Zip deployment details*


### Install configuration

| Setting | Value |
|---|---|
| Install command | `7z2606-x64.exe /S` |
| Uninstall command | `"C:\Program Files\7-Zip\Uninstall.exe" /S` |
| Install behavior | System |
| Detection rule | `C:\Program Files\7-Zip`, check for `7zFM.exe` (file exists) |
| Return codes | Defaults |

**Installation:** `/S` runs the installer with no prompts/windows, which is needed to install in the background. The switch was first suggested by an AI tool, then confirmed against [7-Zip FAQ](https://www.7-zip.org/faq.html#:~:text=How%20can%20I%20install%207%2DZip%20in%20silent%20mode%3F). The install succeeded on the test VM.

**Detection:** Intune checks `C:\Program Files\7-Zip` for the *7-Zip* executable file `7zFM.exe` to determine if it is installed. The path was initially set to the 32-bit location deliberately, to observe how Intune reports a detection failure - see [*troubleshooting documentation*](troubleshooting.md#win32-app-deployment-failure-7-zip-error-0x87d1041c).


### Testing the app

Syncing the device again showed 2 applications were offered.


![7-Zip downloading to client notification](../screenshots/app-deployment/7z-downloading-noti.png)
![7-Zip successfully installed notification](../screenshots/app-deployment/7z-installed-successfully.png)
*Package installed successfully*

7-Zip shows up in *Installed apps* and functions.

![7-Zip showing as installed](../screenshots/app-deployment/7z-installed.png)

### Validating

The status of both applications show as "Installed" on the device details.
![Both apps installed](../screenshots/app-deployment/both-apps-installed-correctly.png)

Each app deployment on Intune shows as installed on 1 device, the test VM.

![Both apps installed Intune Client Apps dashboard](../screenshots/app-deployment/apps-installed-intune.png)


### Uninstallation (Z-Zip)
The `SG-Win-Test-Devices` security group was removed from the "Install" assignments and added to the "Uninstall" assignments, and shortly after syncing the device *7-Zip* was deleted.


![7-Zip uninstalled](../screenshots/app-deployment/7z-uninstall.png)
*7-Zip uninstalled*