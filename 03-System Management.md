# System Management
When component is registered, you can manage Services with PowerShell or MMC Console.
Some PowerShell Cmdlet are only running on primary servers, and MMC is limited to manage users on secondary servers

## Enable or Disable MFA
>+ Log on the a primary ADFS server  as administrator
>+ Launch a new PowerShell session as administrator
>+ type **get-help Enable-MFASystem –detailed** to get information.
>+ type **get-help Disable-MFASystem –detailed** to get information.
>+ Enter your command>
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
>+ Enter your command>
>```powershell
> Restart-MFAComputerServices -Identity yourserver.fqdn
>```
>```powershell
>Restart-MFAFarmServices
>```
## Manage Firewall between ADFS Servers
MFA is using notifications between servers. Notifications are working with a low level broadcast mechanism limited to the server farm (mailslots)
To enable communication between your ADFS servers you must : 
>+ Activate netbios over tcpip
>+ Open tcp and udp ports between servers on firewall's domain zone

>+ Log on the ADFS server you want to manage firewal as administrator
>+ Launch a new PowerShell session as administrator
>+ type **get-help Set-MFAFirewallRules –detailed** to get information.
>+ Enter your command>

>```powershell
>Set-MFAFirewallRules  # using MFA Server list
>```
>```powershell
>Set-MFAFirewallRules -ComputersAllowed '172.16.0.1, 172.17.0.50'
>```
> *Managing firewall rules is only possible with PowerShell (not in MMC)*

## Managing Servcies with MMC
>+ Log on the a primary ADFS server  as administrator
>+ Launch MMC snappin

![MMC System](system.png)