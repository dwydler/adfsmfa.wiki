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
- Set-MFAFirewallRules
- Get-MFAFarmInformation
- Import-MFASystemConfiguration
- Export-MFASystemConfiguration

### Managing ADFS Servers
- Get-MFAComputers
- Register-MFAComputer
- Unregister-MFAComputer
- Restart-MFAComputerServices

### Managing Config Properties
- Get-MFAConfig
- Set-MFAConfig
- Set-MFAThemeMode
- Set-MFAPolicyTemplate
- Reset-MFAThemesList

### Managing Providers
- Get-MFAProvider
- Set-MFAProvider
- Export-MFAMailTemplates (email provider)
- Install-MFASamples (samples for developpers)

### Managing Storage
- Get-MFAStore
- Set-MFAStore
- Set-MFAActiveDirectoryTemplate

- New-MFADatabase
- Upgrade-MFADatabase

### Managing Security
- Get-MFASecurity
- Set-MFASecurity
- Set-MFAEncryptionVersion
- Update-MFACredentials
- Install-MFACertificate
- Install-MFACertificateForADFS
- Update-MFACertificatesAccessControlList
- Clear-MFAOrphanedRSAKeyPairs

### Configuration Cache Management

- Refresh-MFAConfigurationCache
- Update-MFAConfigurationCache
- Clear-MFAConfigurationCache

### MFA as Primary authentication method (Adfs 2019)

- Set-MFAPrimaryAuthenticationStatus (adfsmfa must be removed from second factors)

### Managing Threat Detection (Adfs 2019)

- Register-MFAThreatDetectionSystem
- Unregister-MFAThreatDetectionSystem
- Update-MFAThreatDetectionData