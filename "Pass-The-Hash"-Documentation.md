## Prerequisites

Windows Server (Domain Controller)

Windows 10 Desktop on same network as Windows Server noted above

## Server Side Set Up

Spin up a "sysprepped" Windows Server and configure it to be a Domain Controller (shire.local). Create account on the domain that will be used to find vulnerable passwords. A user we will create will be "gandalf" which will have the same password as another gandalf account that was breached in an earlier lab.

Spin up a "sysprepped" Windows 10 Desktop and make sure it is configured on the same network as Shire.local. Rename the machine and then join it to the domain.

Back onto your Server, we will now want to install DSInternal suite of PSModules. Open up a powershell admin window and run these commands to do so:

`Save-Module DSInternals -Path C:\Windows\System32\WindowsPowershell\v1.0\Modules`

`Set-ExecutionPolicy Unrestricted`

`Install-Module DSInternals`

`Import-Module DSInternals`

After this is done, reboot the server.

After the server is rebooted, log back in with domain admin account. We will now need to copy AD's database files through a shadow volume

Open up a cmd admin window and run these commands to do so:

`mkdir c:\extract`

`vssadmin create shadow /for=c:`

`copy \\?\GLOBALROOT\Device\HarddiskVolumeShadowCopy1\windows\ntds\ntds.dit c:\Extract\ntds.dit`

`reg SAVE HKLM\SYSTEM c:\Extract\sys`

![](https://github.com/richnadeau/Capstone/blob/main/PTH/Screenshots/ShadowADDB.png?raw=true)