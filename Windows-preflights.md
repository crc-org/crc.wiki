On Windows, setting up the system is shared between the installer (msi or chocolatey) and crc preflights

## MSI

The installer:
- creates the `crc-users` group
- adds the current user to the `crc-users` group
- sets up the `admin-helper` service
- creates the registry key required by hvsock
- adds the user to the hyper-v admin group
- installs hyper-v
- configures SMB for file sharing

## Chocolatey
