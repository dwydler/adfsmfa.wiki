# System Management
When component is registered, you can manage Services with PowerShell or MMC Console.
Some PowerShell Cmdlet are only running on primary servers, and MMC is limited to manage users on secondary servers



## Enable or Disable MFA

>+ Log on the a primary ADFS server  as administrator
>+ Launch a new PowerShell session as administrator
>+ type **get-help Enable-MFASystem –detailed** to get information.
>+ type **get-help Disable-MFASystem –detailed** to get information.
>+ Enter your command
>```powershell
>Enable-MFASystem
>```
>```powershell
>Disable-MFASystem
>```



## Restarting Servers or Farm Services

>+ Log on the a primary ADFS server  as administrator
>+ Launch a new PowerShell session as administrator
>+ type **get-help Restart-MFAComputerServices –detailed** to get information.
>+ type **get-help Restart-MFAFarmServices –detailed** to get information.
>+ Enter your command
>```powershell
> Restart-MFAComputerServices -Identity yourserver.fqdn
>```
>```powershell
>Restart-MFAFarmServices
>```



## Manage Firewall between ADFS Servers

MFA is using notifications between servers. Notifications are working with a low level broadcast mechanism limited to the server farm (NamedPipes)
To enable communication between your Adfs servers you must : 

>+ Activate netbios over tcpip
>
>+ Open tcp and udp ports between servers on firewall's domain zone
>
>+ Log on the Adfs server you want to manage firewal as administrator
>
>+ Launch a new PowerShell session as administrator
>
>+ type **get-help Set-MFAFirewallRules –detailed** to get information.
>
>+ Enter your command
>
>  ```powershell
>  Set-MFAFirewallRules  # using MFA Server list
>  ```
>  ```powershell
>  Set-MFAFirewallRules -ComputersAllowed '172.16.0.1, 172.17.0.50'
>  ```
>  *Managing firewall rules is only possible with PowerShell (not in MMC)*



## Manage certificates private keys

If you have created MFA certificates (RSA) in previous installations, you must update Access Control List. to give the good rights on the certificates private keys for the Adfs service and the Adfs account 

>+ Log on the ADFS server you want to manage certificates as administrator
>+ Launch a new PowerShell session as administrator
>+ type **get-help Update-MFACertificatesAccessControlList  –detailed** to get information.
>+ Enter your command
>```powershell
>Update-MFACertificatesAcessControlList
>
>Update-MFACertificatesAcessControlList -CertsKind (AllCerts | MFACerts | ADFSCerts | SSLCerts)
>```
>This cmdlet only add or update ACL, by default all certificates private keys are updated (AllCerts)
>
>Also available in MMC under Service Status Node



## Manage orphaned private keys

We found that on Adfs 2016 and 2019, each time the adfssrv service is restarted, or every 30 minutes. a new "Key/Pair", yes ! a private key is generated in the C:\ProgramData\Microsoft\Crypto\RSA\MachineKeys server directory.
These additional keys are not attached to any certificate or other. Really very strange, it still seems that it is a bug of Adfs interacting with the Framework, that Microsoft really takes time to correct ... 

This problem concerns precisely the key of the SSL certificate.

To avoid ending up with several thousand files in this directory (it's a security problem), you can either use a PowerShell command from time to time or activate a regular cleaning process.

> - Log on the ADFS server you want to manage certificates as administrator
>
> - Launch a new PowerShell session as administrator
>
> - type **get-help  Clear-MFAOrphanedRSAKeyPairs  –detailed** to get information.
>
> ```powershell
> Clear-MFAOrphanedRSAKeyPairs
> ```
>
> To enable the garbage job you must lauch **Regedit** on each server concerned
>
> - Navigate to  **HKLM\Software\MFA** 
>
> - Change the value of **PrivateKeysCleanUpEnabled** to **1**
>
> - Restart the MFA Service with powershell   
>
> ```powershell
> Restart-Service mfanotifhub
> ```



## Managing Services with MMC

>+ Log on the a primary ADFS server  as administrator
>+ Launch MMC snappin

![MMC System](system.png)