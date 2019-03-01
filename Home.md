# Multi-Factor Authentication for ADFS 2012r2/2016/2019

This project can help you to implement multi-factor authentication without requiring any additional provider.

You can download a fully functional solution or modify the source code to build your own solution.

MFA helps secure user sign-ins for on-premise or cloud services beyond just a single password. With MFA, users are required to enter a confirmation code, which is send to their phones, email account or via an authenticator application (Microsoft authentication, Google Authentication) after correctly entering their passwords.

**What I Know (password) and What I Hold (device) are the keys of MFA.**

For example, if you user password is compromised by a hacker, he can’t activate your application (business email) because **You have** the code that can grant access to the app.
___
## Downloads
* <https://github.com/neos-sdi/adfsmfa/releases>
___
## Installation & Documentation
* [Installation](01-Installation.md)
* [UnInstallation](02-UnInstallation.md)
* [System Configuration and management](03-System%20Management.md)
* [General Settings management](04-General%20Settings.md)
* [Storage management](05-Data%20Storage.md)
* [MFA Providers](06-MFA%20Providers.md)
  * [OTP Provider](06A-MFA%20TOTP%20Provider.md)
  * [Email Provider](06B-MFA%20Email%20Provider.md)
  * [External Provider](06C-MFA%20External20Provider.md)
  * [Microsoft Azure Provider](06D-MFA%20Azure%20Provider.md)
* [Users management](07-Users%20Management.md)
* [PowerShell Commands](08-PowerShell%20Commands.md)

## Development
* [Localizing Web UI](09-Localization.md)
* [Building an External Provider](10-DEV%20External%20Provider.md)
* [Building a Custom Provider](11-DEV%20Custom%20Provider.md)
* [Building a Custom Keys manager](12-DEV%20Custom%Keys%20Manager.md)
___
![Neos Logo](logo.png)
## neos-sdi
Neos-SDI is a global business and technology consulting firm that leads organizations toward innovative growth faster through the identification, application and support of inspired technology solutions. By leveraging our unique methodologies, we are able to help our clients envision the unique ways technology can be successfully applied to their business. Our envisioning sessions are intended to inspire the use of technology in differentiated ways in order to optimize our client's potential for growth. Founded in Paris in 2001, the source of Neos-SDI’s success is attributed to over 150 certified consultants, and 14 gold and two silver Microsoft Partner competencies; making Neos-SDI one of the top 10 Microsoft Partners worldwide.

Feel free to follow our projects on github

Multi-Factor Authentication for ADFS (this one) : <https://github.com/neos-sdi/adfsmfa>

SharePoint Identity Service Application (Claim Provider for SharePoint 2013/2016) : <https://github.com/neos-sdi/spidentityservice>
