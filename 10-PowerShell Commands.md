# PowerShell Commands

List of PowerShell commands by themes.

You can type  PS>get-help command -full view syntax.

### Managing Users 

- Get-MFAUsers 
- Set-MFAUsers
- Add-MFAUsers
- Remove-MFAUsers
- Enable-MFAUsers
- Disable-MFAUsers
- Import-MFAUsersCSV
- Import-MFAUsersXML
- Import-MFAUsersADDS

### Managing Configuration
- Register-MFASystem
- Unregister-MFASystem
- Enable-MFASystem
- Disable-MFASystem
- Import-MFASystemConfiguration
- Export-MFASystemConfiguration
- Set-MFAFirewallRules
- Get-MFAFarmInformation

### Managing ADFS Servers
- Get-MFAComputers
- Register-MFAComputer
- Unregister-MFAComputer
- Restart-MFAFarmServices
- Restart-MFAComputerServices

### Managing Config Properties
- Get-MFAConfig
- Set-MFAConfig
- Set-MFAThemeMode
- Set-MFAPolicyTemplate
- Set-MFAEncryptionVersion

### Managing Providers
- Get-MFAProvider
- Set-MFAProvider

### Managing Storage
- Get-MFAStore
- Set-MFAStore
- Set-MFAActiveDirectoryTemplate

- New-MFADatabase
- Upgrade-MFADatabase
- New-MFASecretKeysDatabase

### Managing Security
- Get-MFASecurity
- Set-MFASecurity
- Set-MFAEncryptionVersion
- Install-MFACertificate
- Install-MFACertificateForADFS
- Update-MFACertificatesAccessControlList
- Clear-MFAOrphanedRSAKeyPairs

### MFA as Primary authentication method (Adfs 2019)

- Set-MFAPrimaryAuthenticationStatus (adfsmfa must be removed from second factors)

### Managing Threat Detection (Adfs 2019)

- Register-MFAThreatDetectionSystem
- Unregister-MFAThreatDetectionSystem
- Update-MFAThreatDetectionData