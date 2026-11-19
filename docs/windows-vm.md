# Environment (VM) Setup

## Objective
Set up a Windows 11 virtual machine for testing Microsoft Entra ID and Intune.

## Configuration 

| Component | Configuration |
| - | -|
| Host | Windows 11 Home|
| Hypervisor | VirtualBox|
| Guest | Windows 11 Education 25H2|
| RAM | 8GB |
| vCPUs | 4 |
| Disk | 64GB|
| Security | EFI and TPM 2.0 |

*See [Fig. 1](#vm-configuration)*.

## Setup
Installed Windows 11 using an ISO obtained through Azure Education

After installation: 
- Installed Windows updates and activated Windows 11 *[(Fig. 2)](#windows-activation)*.
- Installed VirtualBox Guest Additions.
- Took snapshot of blank environment before any Entra ID / Intune setup *[(Fig. 3)](#fresh-installation-snapshot)*.

## Screenshots
### VM configuration
![VirtualBox VM configuration](../screenshots/windows-vm/vm-settings.png)

### Windows activation
![Windows activation status](../screenshots/windows-vm/Activate-VM-windows.png)

### Fresh installation snapshot
![Clean VirtualBox snapshot](../screenshots/windows-vm/vm-snapshot-1.png)

## Notes
Initially couldn't copy text from host to guest VM. Resolved by installing Guest Additions and enabling the shared clipboard in VirtualBox.