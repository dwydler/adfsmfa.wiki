# MFA 3.0 for ADFS (2019/2016/2012R2)
04/24/2020
### Version 3.0 with Biometric authentication (WebAuthN)
##### Build : 3.0.0.10

#### Enhancements
- New languages generated with "Azure Cognitive Services" So, it's not perfect...
-- **Danish**
-- **Japanese**
-- **Quebec** 

If you have better translations, you can make a pull request with your modified resources files

Uninstall prior msi (3.0.0.x)
install this one (3.0.0.10)

# MFA 3.0 for ADFS (2019/2016/2012R2)
04/22/2020
### Version 3.0 with Biometric authentication (WebAuthN)
##### Build : 3.0.0.3

#### Enhancements
- administrative emails are send now by default the "default country language", no change for mails initiated by users. see :  https://github.com/neos-sdi/adfsmfa/issues/99

Uninstall prior msi (3.0.0.x)
install this one (3.0.0.3)

# MFA 3.0 for ADFS (2019/2016/2012R2)
04/16/2020
### Version 3.0 with Biometric authentication (WebAuthN)
##### Build : 3.0.0.2

#### Enhancements
- ADDS added support for multiple subdomains and multiple forests. see :  https://github.com/neos-sdi/adfsmfa/issues/97

Uninstall prior msi (3.0.0.x)
install this one (3.0.0.2)

# MFA 3.0 for ADFS (2019/2016/2012R2)
04/07/2020
### Version 3.0 with Biometric authentication (WebAuthN)
##### Build : 3.0.0.1

#### Bug corrections
- Registry keys problem resolved. see :  https://github.com/neos-sdi/adfsmfa/issues/96

Uninstall prior msi (3.0.0.0)
install this one (3.0.0.1)


# MFA 3.0 for ADFS (2019/2016/2012R2)
04/04/2020
### Version 3.0 with Biometric authentication (WebAuthN)
##### Build : 3.0.0.0

#### Enhancements
- All communications between Adfs Server ar now made with __WinRM__ (WsMan). Legacy protocols have been removed.
- You have to run the PS cmdlet __Set-MFAFirewallRules__
- Ports __5985__ (WinRM http), __5986__ (WinRM https), __5987__ (MFA TCP Service) must be open in local firewalls
- You must enable WinRM on each Adfs Server : at command prompt type __WinRM quickconfig__.
- Installation and Configuration Windows Remote Management : https://docs.microsoft.com/en-us/windows/win32/winrm/installation-and-configuration-for-windows-remote-management.
- Added 3 PowerShell cmdlet to manage configuration cache 

__Remember that this version require that your servers have the Microsoft .Net Framework 4.7.2 up to date !!
Biometric Provider require that.__
See : https://github.com/abergs/fido2-net-lib/pull/65

follow steps : https://github.com/neos-sdi/adfsmfa/wiki/03-UpgradeFromPrevious
Uninstall prior msi (2.x.x.x)
install this one (3.0.0.0)

# MFA 2.5 for ADFS (2019/2016/2012R2)
03/05/2020
### Version 2.5 with Biometric authentication (WebAuthN)
Build : 2.5.4720.9000

#### Enhacements :  ADFS 2019
- Added support for Adfs 2019 to set adfsmfa as Primary Authenticator.<br>In this case you must disable all secondary methods or choose another than adfsmfa.
- Added cmdlet to set Primary Authentication Enabled. User Registration is disabled, and some providers are not available (email, external and Azure)<br><b>Set-MFAPrimaryAuthenticationStatus $True ou $False</b>
- Added Component for Threat management (first version), with small database of IPs to blackList<br><b>- Register-MFAThreatDetectionSystem</b> to activate threat detection.<br><b>- UnRegister-MFAThreatDetectionSystem</b> to unregister threat detection.<br><b>- Update-MFAThreatDetectionData</b> to update ips from the modified threat config database (\ProgramFiles\MFA\Config\threatconfig.db). You can edit this file as text file, ips must be separated by <b>;</b> 

#### Bug Correction : ALL Versions
- JavaScript correction when detecting biometric device.

__Remember that this version require that your servers have the Microsoft .Net Framework 4.7.2 up to date !!
Biometric Provider require that.__
See : https://github.com/abergs/fido2-net-lib/pull/65

Uninstall prior msi (2.5.0.0)
install this one (2.5.4720.9000)

﻿# MFA 2.5 for ADFS (2019/2016/2012R2)

02/27/2020
### Version 2.5 with Biometric authentication (WebAuthN)
Build : 2.5.4720.8000

Small update for Adfs 2019
#### Enhacements : 
- Added support for Adfs 2019 to set adfsmfa as Primary Authenticator.
- In this case you must disable all secondary methods or choose another than adfsmfa

__Remember that this version require that your servers have the Microsoft .Net Framework 4.7.2 up to date !!
Biometric Provider require that.__
See : https://github.com/abergs/fido2-net-lib/pull/65

Uninstall prior msi (2.5.0.0)
install this one (2.5.4720.8000)


# MFA 2.5 for ADFS (2019/2016/2012R2)

02/27/2020
### Version 2.5 with Biometric authentication (WebAuthN)
Build : 2.5.4720.8000

Small update for Adfs 2019
#### Enhacements : 
- Added support for Adfs 2019 to set adfsmfa as Primary Authenticator.<br>In this case you must disable all secondary methods or choose another than adfsmfa

__Remember that this version require that your servers have the Microsoft .Net Framework 4.7.2 up to date !!
Biometric Provider require that.__
See : https://github.com/abergs/fido2-net-lib/pull/65

Uninstall prior msi (2.5.0.0)
install this one (2.5.4720.8000)

# MFA 2.5 for ADFS (2019/2016/2012R2)

02/25/2020
### Version 2.5 with Biometric authentication (WebAuthN)
Build : 2.5.4720.7000

#### Enhacements : 
- bug correction for Windows 2012r2 and 2016 Console crash when saving MMC
- __Wiki and PDF help files__

__Remember that this version require that your servers have the Microsoft .Net Framework 4.7.2 up to date !!
Biometric Provider require that.__
See : https://github.com/abergs/fido2-net-lib/pull/65

Uninstall prior msi (2.5.0.0)
install this one (2.5.4720.7000)


# MFA 2.5 for ADFS (2019/2016/2012R2)

02/20/2020
### Version 2.5 with Biometric authentication (WebAuthN)
Build : 2.5.4720.6000

#### Enhacements : 
- bug correction in generation of certificates on Windows 2012R2 (evolution CERTENROLLLib Com Object)
- bug correction for Windows 2012r2 on WebAuthN (the claim is case sensitive in W2012r2)
- added a job in the MFA Hub Service to clean orphaned private keys (you can change this behavior in registry of each server HKLM\Software\MFA) but deactivated by default. 

- Persistance flag removed for certificates
- Library dependency not included in previous build (affect webauthN)

- __Wiki and PDF help files, soon...__

__Remember that this version require that your servers have the Microsoft .Net Framework 4.7.2 up to date !!
Biometric Provider require that.__
See : https://github.com/abergs/fido2-net-lib/pull/65

Uninstall prior msi (2.5.0.0)
install this one (2.5.4720.6000)



# MFA for ADFS (Windows 2012 r2/2016/2019) Release 2.5 (2.5.4720.3001)

02/06/2020
### Version 2.5 with Biometric authentication (WebAuthN)

#### Enhacements : 
- bug correction in cmdlet  __Update-MFACertificatesAccessControlList__

__The future next version (.5000 ??) will include Wiki and PDF help files, more auto-completion in Cmdlets.__

__Remember that this version require that your servers have the Microsoft .Net Framework 4.7.2 up to date !!
Biometric Provider require that.__
See : https://github.com/abergs/fido2-net-lib/pull/65

Uninstall prior msi (2.5.0.0)
install this one (2.5.4720.3001)

_Something strange on my different platforms : When Adfs service is restarted (with or without ADFSMFA), 2 new files are created in __C:\ProgramData\Microsoft\Crypto\RSA\MachineKeys__ for the SSL certificate._

_This do not appen on ADFS2012 R2 with Framework 4.8 (Wid or SQL), but this behavior is reproducible on ADFS 2016 and 2019 (Wid or SQL) with Framework 4.7.2 or 4.8. Have you experienced same behavior ?_

# MFA for ADFS (Windows 2012 r2/2016/2019) Release 2.5 (2.5.4720.3000)
02/04/2020
### Version 2.5 with Biometric authentication (WebAuthN)

#### Enhacements : 
- Cmdlets refactoring for __Register-MFASystem__ and __UnRegister-MFASystem__
- Refactoring and stability for Notifications Service (communications betwwen farm's servers)
- bug correction in MMC

__The future next version (.5000 ??) will include Wiki and PDF help files, more auto-completion in Cmdlets.__

__Remember that this version require that your servers have the Microsoft .Net Framework 4.7.2 up to date !!
Biometric Provider require that.__
See : https://github.com/abergs/fido2-net-lib/pull/65

Uninstall prior msi (2.5.0.0)
install this one (2.5.4720.3000)

# MFA for ADFS (Windows 2012 r2/2016/2019) Release 2.5 (2.5.4720.2000)
01/30/2020
### Version 2.5 with Biometric authentication (WebAuthN)

#### Enhacements : 
- Cmdlets refactoring for Config, DataStores, Security (eg : __Get-MFAStore -Store SQL__)
- bugs correction in MMC

#### Security
- Password encryption in configuration file

Uninstall prior msi (2.5.0.0)
install this one (2.5.4720.2000)

# MFA for ADFS (Windows 2012 r2/2016/2019) Release 2.5 (2.5.4720.1000)
01/22/2020
### Version 2.5 with Biometric authentication (WebAuthN)

#### Enhacements : 
- Added MMC/PS to update MFA Certificates ACLs fter deployment on other ADFS Servers
- Added cmdlet : __Update-MFACertificatesAcessControlList -CleanOrphaned__
- bug correction in MMC

Uninstall prior msi (2.5.0.0)
install this one (2.5.4720.1000)

# MFA for ADFS (Windows 2012 r2/2016/2019) Release 2.5 (2.5.4720.0000)
01/21/2020
### Version 2.5 with Biometric authentication (WebAuthN)

#### Enhacements : 
- Added full support of acl on certificates privatekey
- Many bug corrections in MMC
- Fully tested all possible configuration

#### Security
- Ability to configure __High Trust__ configuration, by removing roles to the ADFS Service Account (Domain Admins and/or Buildtin Admin). Will be detailled soon in documentation.

#### To DO :
- Documentation dedicated to version 2.5.

feel free to post your comments and ideas, and __star__ this project if you like it

# MFA for ADFS (Windows 2012 r2/2016/2019) 2.5 Beta 1 (2.5.1.0000)
01/14/2020
Version 2.5 Beta 1

Release 2.5 for ADFS 2012r2/2016 and  2019

#### Enhacements : 
- Added native support of __certificates per user for ADDS and SQL configuration__
- Remove MMC node for CUSTOM certificates sample (always available and configurable with PowerShell. Sample is deprecated, in the future perhaps a new sample...)

- bug correction in sql scripts
- bug correction in MMC
- final structures of tables for SQL

#### To DO :
- more testing on different topologies and OS versions.
- Documentation dedicated to version 2.5.

#### Final release soon 

feel free to post your comments and ideas

Uninstall prior msi (2.5.0.0)
install this one (2.5.1.0000)

# MFA for ADFS (Windows 2012 r2/2016/2019) 2.5 Preview 6 (2.5.0.0006)
01/13/2020
Version 2.5 Preview

Release 2.5 for ADFS 2012r2/2016 and  2019

- bug correction in sql scripts
- final structures of tables for SQL

Uninstall prior msi (2.5.0.0)
install this one (2.5.0.0006)

# MFA for ADFS (Windows 2012 r2/2016/2019) 2.5 Preview 5 (2.5.0.0005)
01/10/2020
Version 2.5 Preview

Release 2.5 for ADFS 2012r2/2016 and  2019

#### Enhacements : 
- Bugs correction in MMC.
- Schema Templates for ADDS (MMC/PS)
- LDIF file for custom schema extension for ADDS
  _you must change the distinguished names in the file MFA.SCHEMA.LDF (DC=x to DC=mycompany,DC=com)_
  _Copy modified MFA.SCHEMA.LDF on your domain controller_
  _Deploy it with **LDIFDE -i -u -f MFA.SCHEMA.LDF**_ as domain administrator
  _Repeat operations for each domain_
  _Attributes are marked as confidential and replicable in global catalog_ 

**Modifying ADDS schema is not reversible !!!**
**Under no circumstances should you use this preliminary version in production. 
Please test this one on a lab before**

#### Next : 
- More Tests
- SQL Tables structures to be definitevely fixed.
- Documentation
- Licences in files ( https://github.com/abergs/fido2-net-lib)

Uninstall prior msi (2.5.0.0)
install this one (2.5.0.0005)

# MFA for ADFS (Windows 2012 r2/2016/2019) Preview 4 (2.5.0.0004)
01/06/2020
Version 2.5 Preview

Release 2.5 for ADFS 2012r2/2016 and  2019

#### Enhacements : 
- Fast authentification for biometrics (MMC).
  _if user wants to access options, he must cancel the first solicitation, and after he can go the manage options_
- Select ADDS templates for choosing attributes (MMC)

#### Next : 
- Custom MFA extension for ADDS schema (LDIF alteration of ADDS Schema)

Uninstall prior msi (2.5.0.0)
install this one (2.5.0.0004)

# MFA for ADFS (Windows 2012 r2/2016/2019)2.5 Preview 3 (2.5.0.0003)
01/02/2020
Version 2.5 Preview

Release 2.5 for ADFS 2012r2/2016 and  2019

#### Bugs corrections

- previously we used aaguid as the property allowing us to identify each specific record for a device, for those who looked at the wc3c specifications, it was an error, so the last update corrects this problem, now we use the public property Id of the security descriptor which guarantees uniqueness.

- We have also changed the structure of the SQL tables, to allow direct access to the Id of the descriptor, and possibly in the future the possibility (if the next version of ADFS allows it) to operate in "UserName Less" with WebAuthN. If this is the case, you must delete KEYDESCS and KEYS tables to rerun Upgrade-MFADatabase. however you will lose the different registrations made by your users.

Remember that this is a "Preview" version

__Happy New Year !__

Uninstall prior msi (2.5.0.0)
install this one (2.5.0.0003)

# MFA for ADFS (Windows 2012 r2/2016/2019) 2.5 Preview 2  (2.5.0.0002)
12/23/2019
Version 2.5 Preview

Release 2.5 for ADFS 2012r2/2016 and  2019

#### Enhacements : 
- UI and Wizards

#### Next : 
- ADDS schemas customization and according Console and PowerShell

Some bugs finded, so, please wait for a quickly release 2.5.0.0003.

Uninstall prior msi (2.5.0.0)
install this one (2.5.0.0002)

# MFA for ADFS (Windows 2012 r2/2016/2019) 2.5 Preview 1  (2.5.0.0001)
12/17/2019
Version 2.5 Preview

Release 2.5 for ADFS 2012r2/2016 and  2019

#### Enhacements : 
- __Biometric WebAuthN Provider__
- Console and Cmdlets

Based on https://github.com/abergs/fido2-net-lib project 
Anders Åberg and Alex Seigler (@abergs and @aseigler) and many others

Here I would like to thank everyone who has invested in this project. 
Their work is enormous and I think that a heavy personal investment had to be provided. 
Congratulations again !

### Warning

**Under no circumstances should you use this preliminary version in production. 
Please test this one on a lab, and try to validate as many devices as possible**

Uninstall prior msi (2.4.0.0)
install this one (2.5.0.0001)
