<div class="wikidoc">
<h1><font style="font-weight:bold">Documentation MFA Identity Server 1.x</font></h1>
<p>&nbsp;</p>
<h3><font style="font-weight:bold">Edit configdata.xml</font></h3>
<p>this file is passed when registering the extension with ADFS, and these information are stored securely in ADFS configuration. this must be done on the primary ADFS Server, not on ADFS Proxies.</p>
<h3><font style="font-weight:bold">MFAConfig general params</font></h3>
<p><font color="#0000ff">&lt;MFAConfig DeliveryWindow=&quot;300&quot; TOTPShadows=&quot;2&quot; MailEnabled=&quot;true&quot; SMSEnabled=&quot;false&quot; AppsEnabled=&quot;true&quot; Algorithm=&quot;SHA1&quot; Issuer=&quot;your company&quot; UseActiveDirectory=&quot;true&quot; CustomUpdatePassword=&quot;true&quot; KeyGenerator=&quot;ClientSecret512&quot;&gt;</font></p>
<ul>
<li><font color="#000000">DeliveryWindow : Duration max between send on TOTP code and signing, in seconds, this parameter is only used in mail notifications, for authenticator apps it&rsquo;s by default 30 seconds to be compatible with Google and Microsoft&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</font></li><li>SMSEnabled : <strong>True</strong> if you want to implement your own external OTP provider, or use the Azure MFA demo (new in version 1.1.0.0)&nbsp;
</li><li>MailEnabled : <strong>True </strong>by default, if you want to use email validation
</li><li>AppsEnabled : <strong>True</strong> if you want to use authenticators applications
</li><li>Algorithm : <strong>SHA1&nbsp; </strong>always this value if you want to be compatible with Google and Microsoft implementations (gmail, live, Synology, etc&hellip; the protocol can be strongest, but&hellip; they all respect your privacy)
</li><li>Issuer : <strong>Your company Name&nbsp; </strong>this is used in email for example (eg: neos-sdi)
</li><li>UseActiveDirectory : <strong>True</strong>&nbsp;&nbsp; if your want to store each user secret key in ADDS,
<strong>False </strong>if you want to use SQL-Server Database. </li><li>CustomUpdatePassword : <strong>True</strong>&nbsp; if you want to use our custom pwd form, False to use MS updatepassord form.
</li><li>KeyGenerator :&nbsp; When registering, the option choose to generate the secret key (Guid, ClientSecret128, ClientSecret256, ClientSecret384,
<strong>ClientSecret512)</strong> </li><li>TOTPShadows : when time is not really accurate, use the current code and 2 prior and next totp codes.
</li></ul>
<h3><font style="font-weight:bold">MFAConfig email params</font></h3>
<p><font color="#0000ff">&lt;SendMail Company=&quot;your company description&quot; from=&quot;</font><a href="mailto:youremail@youcompany"><font color="#0000ff">youremail@youcompany</font></a><font color="#0000ff">&quot; username=&quot;youraccount&quot; password=&quot;yourpassword&quot; host=&quot;youmailserver&quot;
 port=&quot;587&quot; useSSL=&quot;true&quot; /&gt;</font></p>
<p><font color="#000000">All the parameters to connect to your mail server for sending an email to a secondary address for a user. remember, these informations are stored in the ADFS configuration Database.</font></p>
<h3><font style="font-weight:bold">MFAConfig SQL Server params</font></h3>
<p><font color="#0000ff">&lt;SQLServer ConnectionString=&quot;Password=tou password;Persist Security Info=True;User ID=youruser;Initial Catalog=yourdatabase;Data Source=yoursqlserver&quot; /&gt;</font></p>
<p><font color="#000000">The connection string used to connect to the MFA configuration DB (if UseActiveDirectory=False), you must create the database with the script provided &ldquo;full-create-mfa-db.sql&rdquo;</font></p>
<h3><font style="font-weight:bold">MFAConfig ADDS params</font></h3>
<p><em><font color="#0000ff">&lt;ActiveDirectory<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; DomainAddress=&quot;</font><a><font color="#0000ff">ldap://dc=yourdomain</font></a><font color="#0000ff">, dc=com&quot;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Account=&quot;your account allowed to read and write your ADDS&quot;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Password=&quot;tour account password&quot;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; keyattribute=&quot;your secret key&quot;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; mailattribute=&quot;your mail attribute&quot;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; phoneattribute=&quot;your mobile attribute&quot;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; methodattribute=&quot;UI Method attribute&quot;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; notifcreatedateattribute=&quot;key creation date attribute&quot;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; notifvaliditydateattribute=&quot;TOTP validity date attribute&quot;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; notifcheckdateattribute&quot;TOTP check date attribute&quot;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; totpattribute=&quot;totp code attribute&quot;&nbsp; and enabled</font></em><em><font color="#0000ff">attribute=&quot;enabled status attribute&quot;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<br>
&nbsp;&nbsp;&nbsp; /&gt;</font></em></p>
<p><font color="#000000">If you don&rsquo;t specify any of the parameters, this will work if the ADFS service account have sufficient rights to read and write users properties, if not you must specify account related parameters. you can also change the attributes
 used to store some stuff, by default we used <font color="#0000ff">msDS-cloudExtensionAttribute10 to msDS-cloudExtensionAttribute17.</font></font></p>
<p><font color="#000000"><font color="#0000ff">Be carefull ! these default attributes are valid only with ADDS Schema 2012 and up. if your ADDS schema is older you must modify the configuration and provide you own attributes set.</font></font></p>
<table border="0" width="964" cellspacing="0" cellpadding="2">
<tbody>
<tr>
<td valign="top" width="153">Property</td>
<td align="center" valign="top" width="89">Optional</td>
<td valign="top" width="254">AD Attribute</td>
<td valign="top" width="466">Comments</td>
</tr>
<tr>
<td valign="top" width="155">DomainAddress</td>
<td align="center" valign="top" width="92">Yes</td>
<td valign="top" width="254">&nbsp;</td>
<td valign="top" width="466">Your domain address - <a><font color="#0000ff">ldap://dc=yourdomain</font></a><font color="#0000ff">, dc=com</font></td>
</tr>
<tr>
<td valign="top" width="157"><font color="#000000">Account</font></td>
<td align="center" valign="top" width="95">Yes</td>
<td valign="top" width="254">&nbsp;</td>
<td valign="top" width="466">Account allowed to read &amp; write users properties in ADDS</td>
</tr>
<tr>
<td valign="top" width="158">Password</td>
<td align="center" valign="top" width="98">Yes</td>
<td valign="top" width="254">&nbsp;</td>
<td valign="top" width="466">Account password</td>
</tr>
<tr>
<td valign="top" width="160">keyattribute</td>
<td align="center" valign="top" width="100">Yes</td>
<td valign="top" width="254">msDS-cloudExtensionAttribute10</td>
<td valign="top" width="466">string &ndash; secret key</td>
</tr>
<tr>
<td valign="top" width="161">mailattibute</td>
<td align="center" valign="top" width="102">Yes</td>
<td valign="top" width="254">msDS-cloudExtensionAttribute11</td>
<td valign="top" width="466">string &ndash; mail address of the user (secondary)</td>
</tr>
<tr>
<td valign="top" width="162">phoneattribute</td>
<td align="center" valign="top" width="104">Yes</td>
<td valign="top" width="254">msDS-cloudExtensionAttribute12</td>
<td valign="top" width="466">string &ndash; mobile number</td>
</tr>
<tr>
<td valign="top" width="163">methodattibute</td>
<td align="center" valign="top" width="106">Yes</td>
<td valign="top" width="254">msDS-cloudExtensionAttribute13</td>
<td valign="top" width="466">int as string &ndash; UI method attribute</td>
</tr>
<tr>
<td valign="top" width="164">notifycreatedateattribute</td>
<td align="center" valign="top" width="107">Yes</td>
<td valign="top" width="254">msDS-cloudExtensionAttribute14</td>
<td valign="top" width="466">date as UTC string</td>
</tr>
<tr>
<td valign="top" width="164">notifyvaliditydateattribute</td>
<td align="center" valign="top" width="108">Yes</td>
<td valign="top" width="254">msDS-cloudExtensionAttribute15</td>
<td valign="top" width="466">date as UTC string</td>
</tr>
<tr>
<td valign="top" width="164">notifycheckdateattribute</td>
<td align="center" valign="top" width="109">Yes</td>
<td valign="top" width="254">msDS-cloudExtensionAttribute16</td>
<td valign="top" width="466">date as UTC string</td>
</tr>
<tr>
<td valign="top" width="164">
<p>totpattribute</p>
<hr>
<p>enableattibute</p>
<p>&nbsp;</p>
</td>
<td align="center" valign="top" width="110">Yes
<hr>
Yes</td>
<td valign="top" width="254">msDS-cloudExtensionAttribute17
<hr>
msDS-cloudExtensionAttribute18</td>
<td valign="top" width="466">int as string &ndash; used for email validation otherwise &ndash;1
<hr>
bool - user status (enabled/disabled) for MFA</td>
</tr>
</tbody>
</table>
<p>&nbsp;</p>
<p><strong><font size="4">MFAConfig ExternalOTPProvider</font></strong></p>
<p><font color="#0000ff">&lt;ExternalOTPProvider Company=&quot;your company description&quot; DefaultCountryCode=&quot;FR&quot; Sha1Salt=&quot;yoursalt&quot; FullQualifiedImplementation=&quot;your assembly and classtype&rdquo; &gt;
</font></p>
<p><font color="#0000ff">&lt;!--&nbsp; sample : Neos.IdentityServer.Multifactor.SMS.SMSCall, Neos.IdentityServer.Multifactor.SMS.Azure, Version=1.2.0.0, Culture=neutral, PublicKeyToken=175aa5ee756d2aa2 &ndash;&gt;<br>
&nbsp;&nbsp; &lt;Parameters&gt;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &lt;![CDATA[LICENSE_KEY = &quot;YOUR_LICENCE_KEY&quot;, GROUP_KEY = &quot;YOUR_GROUP_KEY&quot;, CERT_THUMBPRINT = &quot;YOUR_CERT_THUMBPRINT&quot;]]&gt;<br>
&nbsp;&nbsp; &lt;/Parameters&gt;<br>
&lt;/ExternalOTPProvider&gt;</font></p>
<ul>
<li><font color="#000000">Company : Your company Name, this is used in the sms text (eg: neos-sdi)</font>
</li><li>DefaultCountryCode : the default country code for national phone numbers (eg: US, FR)
</li><li>Sha1Salt : string used as salt for SHA1 hash </li><li>FullQualifiedImplementation : ref to your assembly and class type implementing
<font color="#9bbb59">IExternalOTPProvider</font> </li><li><font color="#000000">Parameters : Your parameters as CDATA, you can provide any kind of parameters, remember that it&rsquo;s to your code to parse these values.</font>
</li></ul>
<p>&nbsp;</p>
<p>For more information see :</p>
<ul>
<li>Implementing an External OTP Provider (sms) </li><li>Configuring the Azure MFA demo (sms) </li></ul>
<h2><font color="#000000"><font style="font-weight:bold">Installing MFA IdentityServer</font></font></h2>
<ol>
<li>On each ADFS Server launch a PowerShell instance as administrator </li><li>Run this script &quot;one line at time&quot; (see register multi factor.txt in source code)
</li></ol>
<p><font color="#000000"># change to the path where you unzip the binaries</font></p>
<p><font color="#0000ff">Set-location &quot;your unzip path&quot;</font></p>
<p><font color="#0000ff">[System.Reflection.Assembly]::Load(&quot;System.EnterpriseServices, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a&quot;)<br>
$publish = New-Object System.EnterpriseServices.Internal.Publish</font></p>
<p><font color="#0000ff">net stop adfssrv</font></p>
<p><font color="#0000ff"><font color="#000000"># Register assemblies in the GAC, don't forget to change the path<br>
</font></font><font color="#0000ff">$publish.GacInstall(&quot;your unzip path\Neos.IdentityServer.MultiFactor.dll&quot;)<br>
$publish.GacInstall(&quot;your unzip path\<strong>fr</strong>\Neos.IdentityServer.MultiFactor.Resources.dll&quot;)<br>
$publish.GacInstall(&quot;your unzip path\<strong>es</strong>\Neos.IdentityServer.MultiFactor.Resources.dll&quot;)<br>
$publish.GacInstall(&quot;your unzip path\Neos.IdentityServer.MultiFactor.Common.dll&quot;)<br>
$publish.GacInstall(&quot;your unzip path\Neos.IdentityServer.MultiFactor.QRCodeNet.dll&quot;)</font><font color="#0000ff"><br>
</font># Install External OTP Provider (Sample And Azure MFA) assemblies<br>
<font color="#0000ff">$publish.GacInstall(&quot;your unzip path\Neos.IdentityServer.Multifactor.SMS.Sample.dll&quot;)<br>
$publish.GacInstall(&quot;your unzip path\Neos.IdentityServer.Multifactor.SMS.Azure.dll&quot;)<br>
$publish.GacInstall(&quot;your unzip path\<strong>fr</strong>\Neos.IdentityServer.Multifactor.SMS.Azure.Resources.dll&quot;)<br>
$publish.GacInstall(&quot;your unzip path\<strong>es</strong>\Neos.IdentityServer.Multifactor.SMS.Azure.Resources.dll&quot;)<br>
$publish.GacInstall(&quot;your unzip path\libphonenumber_csharp_portable.dll&quot;)</font></p>
<p><font color="#0000ff">net start adfssrv</font></p>
<p># you must execute these next commands on the primary federation server of the farm only.</p>
<p><font color="#0000ff"><font color="#000000"># Register ADFS Authentication Provider with your configdata.xml<br>
</font>$typeName = &quot;Neos.IdentityServer.MultiFactor.AuthenticationProvider, Neos.IdentityServer.MultiFactor, Version=1.2.0.0, Culture=neutral, PublicKeyToken=175aa5ee756d2aa2&quot;<br>
Register-AdfsAuthenticationProvider -TypeName $typeName -Name &quot;MultiFactorAuthenticationProvider&quot; -Verbose -ConfigurationFilePath &quot;.\configdata.xml&quot;</font></p>
<p><font color="#0000ff">net stop adfssrv<br>
net start adfssrv</font></p>
<h2><font color="#000000"><font style="font-weight:bold">UnInstall MFA IdentityServer</font></font></h2>
<ol>
<li><font color="#000000">On each ADFS Server launch a PowerShell instance as administrator</font>
</li><li><font color="#000000">Run this script &quot;one line at time&quot; (see register multi factor.txt in source code)</font>
</li></ol>
<p><font color="#0000ff"><font color="#000000"># you must execute these next command on the primary federation server of the farm only.</font></font></p>
<p><font color="#0000ff"><font color="#000000"># Unregister ADFS Authentication Provider
</font></font></p>
<p><font color="#0000ff">UnRegister-AdfsAuthenticationProvider -Name &quot;MultifactorAuthenticationProvider&quot;
<br>
</font><font color="#0000ff">net stop adfssrv<br>
net start adfssrv</font></p>
<p><font color="#000000"># you must execute these next command on each federation server of the farm but not on the Proxies (WAP).</font></p>
<p><font color="#000000"># change to the path where you unzip the binaries</font></p>
<p><font color="#0000ff">Set-location &quot;your unzip path&quot;&nbsp; </font></p>
<p><font color="#0000ff">[System.Reflection.Assembly]::Load(&quot;System.EnterpriseServices, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a&quot;)<br>
$publish = New-Object System.EnterpriseServices.Internal.Publish</font></p>
<p><font color="#0000ff">net stop adfssrv</font></p>
<p><font color="#0000ff"><font color="#000000"># Unregister assemblies from the GAC, don't forget to change the path</font></font></p>
<p><font color="#0000ff">$publish.GacRemove(&quot;your unzip path\Neos.IdentityServer.MultiFactor.dll&quot;)<br>
$publish.GacRemove(&quot;your unzip path\<strong>fr</strong>\Neos.IdentityServer.MultiFactor.Resources.dll&quot;)<br>
$publish.GacRemove(&quot;your unzip path\<strong>es</strong>\Neos.IdentityServer.MultiFactor.Resources.dll&quot;)<br>
$publish.GacRemove(&quot;your unzip path\Neos.IdentityServer.MultiFactor.Common.dll&quot;)<br>
$publish.GacRemove(&quot;your unzip path\Neos.IdentityServer.MultiFactor.QRCodeNet.dll&quot;)</font><font color="#0000ff"><font color="#000000"><br>
# UnInstall External OTP Provider (Sample And Azure MFA) assemblies<br>
</font></font><font color="#0000ff">$publish.GacRemove(&quot;your unzip path\Neos.IdentityServer.Multifactor.SMS.Sample.dll&quot;)<br>
$publish.GacRemove(&quot;your unzip path\Neos.IdentityServer.Multifactor.SMS.Azure.dll&quot;)<br>
$publish.GacRemove(&quot;your unzip path\<strong>fr</strong>\Neos.IdentityServer.Multifactor.SMS.Azure.Resources.dll&quot;)<br>
$publish.GacRemove(&quot;your unzip path\<strong>es</strong>\Neos.IdentityServer.Multifactor.SMS.Azure.Resources.dll&quot;)<br>
$publish.GacRemove(&quot;your unzip path\libphonenumber_csharp_portable.dll&quot;)</font><font color="#0000ff"><br>
</font><font color="#0000ff">net start adfssrv</font></p>
<p><font size="5"><strong>Updating MFA Server configuration data</strong></font></p>
<p># Change ADFS Authentication Provider Configuration Data (After modifying configdata.xml)<br>
<font color="#0000ff">Import-AdfsAuthenticationProviderConfigurationData -Name &quot;MultiFactorAuthenticationProvider&quot; -FilePath &quot;.\configdata.xml&quot;
<br>
net stop adfssrv<br>
net start adfssrv</font></p>
<p><font color="#0000ff"><font size="5" color="#000000"><strong>Implementing an External OTP Provider</strong></font></font></p>
<p><font size="3">Why use this API?<br>
- You need to get an access code for single use from an external source, an SMS provider, RSA appliance, Azure, Google or just a pin code stored in your information system.<br>
In this case ADFS take the provided code to validate the two-factor authentication.<br>
At this point, I remind you the original objectives of this project: </font></p>
<ul>
<li>
<div><span id="ouHighlight__73_79TO70_76">Provide</span><span id="noHighlight_0.02320802661556204">
</span><span id="ouHighlight__68_71TO78_80">you</span><span id="noHighlight_0.11411468431897847">
</span><span id="ouHighlight__81_83TO82_82">a</span><span id="noHighlight_0.28064179887680357">
</span><span id="ouHighlight__85_88TO84_88">basis</span><span id="noHighlight_0.8653675981186422">
</span><span id="ouHighlight__90_93TO90_92">for</span><span id="noHighlight_0.17333015622716402">
</span><span id="ouHighlight__95_105TO94_105">implementing</span><span id="noHighlight_0.49168153392640845">
</span><span id="ouHighlight__107_111TO107_110">your</span><span id="noHighlight_0.17745942114496865">
</span><span id="ouHighlight__113_118TO112_114">own</span><span id="noHighlight_0.8017646477150713">
</span><span id="ouHighlight__120_127TO116_123">solution</span><span id="noHighlight_0.2750255972826969">.</span><span id="noHighlight_0.5840665960143494">
</span></div>
</li><li>
<div><span id="ouHighlight__130_131TO126_127">To</span><span id="noHighlight_0.32619271812069145">
</span><span id="ouHighlight__133_139TO129_138">compensate</span><span id="noHighlight_0.6742008980128098">
</span><span id="ouHighlight__141_143TO140_142">for</span><span id="noHighlight_0.654192014494951">
</span><span id="ouHighlight__145_155TO144_146">the</span><span id="noHighlight_0.6624032392608733">
</span><span id="ouHighlight__157_164TO148_156">different</span><span id="noHighlight_0.2947570255065548">
</span><span id="ouHighlight__166_167TO158_164">demands</span><span id="noHighlight_0.30805878916511864">
</span><span id="ouHighlight__169_175TO166_167">of</span><span id="noHighlight_0.05317949451613424">
</span><span id="ouHighlight__177_178TO169_177">customers</span><span id="noHighlight_0.4821958458592763">
</span><span id="ouHighlight__180_189TO179_181">not</span><span id="noHighlight_0.5603989923992522">
</span><span id="ouHighlight__191_193TO183_192">wishing to</span><span id="noHighlight_0.2540281826369127">
</span><span id="ouHighlight__195_207TO194_197">rely</span><span id="noHighlight_0.687802292709536">
</span><span id="ouHighlight__209_210TO199_200">on</span><span id="noHighlight_0.15714243101226527">
</span><span id="ouHighlight__212_218TO202_202">a</span><span id="noHighlight_0.6844245945931417">
</span><span id="ouHighlight__225_225TO204_214">third party</span><span id="noHighlight_0.37590147025594406">
</span><span id="ouHighlight__220_224TO216_222">service</span><span id="noHighlight_0.1589620171054451">,</span><span id="noHighlight_0.5723296975720303">
</span><span id="ouHighlight__237_239TO225_233">concerned</span><span id="noHighlight_0.9144909142975057">
</span><span id="ouHighlight__241_243TO235_238">with</span><span id="noHighlight_0.8955421048599335">
</span><span id="ouHighlight__263_277TO240_245">issues</span><span id="noHighlight_0.731241724003395">
</span><span id="ouHighlight__279_280TO247_248">of</span><span id="noHighlight_0.7751854826430922">
</span><span id="ouHighlight__282_283TO250_264">confidentiality</span><span id="noHighlight_0.5105125235603102">
</span><span id="ouHighlight__285_292TO266_267">or</span><span id="noHighlight_0.8710091234969329"> security.</span></div>
</li></ul>
<p>I remind you that there are a large number of solutions provided by third-party publishers and validated by Microsoft (Gemalto, EMC, Login People, Azure MFA (PhoneFactors), and many others)</p>
<p><a href="https://TechNet.Microsoft.com/en-us/library/dn758113(v=WS.11).aspx">https://TechNet.Microsoft.com/en-us/library/dn758113(v=WS.11).aspx</a></p>
<p>How to code your own solution?</p>
<ul>
<li>You must create a new project with Visual Studio (2012, 2013, 2015) of type assembly .net (Framework 4.5.2 and up)
</li><li>Reference <a href="https://ssl.microsofttranslator.com/bv.aspx?from=&to=en&a=Neos.IdentityServer.MultiFactor.Common.dll">
Neos.IdentityServer.MultiFactor.Common.dll</a> and implement the interface &quot;IExternalOTPProvider&quot;
</li></ul>
<p>There is only one method to encode with the provided parameters you must return a valid code or even zero to indicate an error.</p>
<ul>
<li><font color="#0000ff">int</font> GetUserCodeWithExternalSystem (<font color="#0000ff">string</font> upn,
<font color="#0000ff">string</font> phonenumber, <font color="#0000ff">string</font> email,
<font color="#4bacc6">ExternalOTPProvider</font> externalsys, <font color="#0000ff">
CultureInfo</font> culture); </li><li>Parameters
<ul>
<li>upn : user id; </li><li>phonenumber : Phone number for the user if provided. </li><li>email : email address for the user if provided </li><li>Culture : a CultureInfo object, can be used for Globalization scenarios. </li><li>ExternalOTPProvider : a wrapper class (<a href="https://ssl.microsofttranslator.com/bv.aspx?from=&to=en&a=Neos.IdentityServer.MultiFactor.Common.dll"><font color="#0066cc">Neos.IdentityServer.MultiFactor.Common.dll</font></a>) used to deserialize metadata
 stored in configuration file used by ADFS
<ul>
<li>Company : string describing your company </li><li>DefaultCountryCode : default country code for sms calls, if not provided in the user&rsquo;s phone number
</li><li>Sha1Salt : your salt for hashing the message. </li><li>FullQualifiedImplementation :&nbsp; Full description for your assembly and class (implementing
<font color="#9bbb59">IExternalOTPProvider</font><font color="#000000">), this type will be dynamically loaded and executed at runtime</font>
</li><li>Parameters : Your custom parameters, are stored in CDATA in configuration file. it&rsquo;s up to you to parse, decrypt, deserialize this value.
</li></ul>
</li></ul>
</li></ul>
<p>// Basic Sample</p>
<h6><font size="2" color="#0000ff" face="Consolas">public</font> <font size="2" color="#0000ff" face="Consolas">
<font size="2" color="#0000ff" face="Consolas"><font size="2" color="#0000ff" face="Consolas">class</font></font></font>
<font size="2" color="#2b91af" face="Consolas"><font size="2" color="#2b91af" face="Consolas"><font size="2" color="#2b91af" face="Consolas">SMSCall</font></font></font><font size="2" face="Consolas"><font size="2" face="Consolas"> :
</font></font><font size="2" color="#2b91af" face="Consolas"><font size="2" color="#2b91af" face="Consolas"><font size="2" color="#2b91af" face="Consolas">IExternalOTPProvider</font></font></font></h6>
<h6>{</h6>
<h6><font size="2" color="#0000ff" face="Consolas"><font size="2" color="#0000ff" face="Consolas"><font size="2" color="#0000ff" face="Consolas">public</font></font></font>
<font size="2" color="#0000ff" face="Consolas"><font size="2" color="#0000ff" face="Consolas"><font size="2" color="#0000ff" face="Consolas">int</font></font></font><font size="2" face="Consolas"><font size="2" face="Consolas"> GetUserCodeWithExternalSystem(</font></font><font size="2" color="#0000ff" face="Consolas"><font size="2" color="#0000ff" face="Consolas"><font size="2" color="#0000ff" face="Consolas">string</font></font></font><font size="2" face="Consolas"><font size="2" face="Consolas">
 upn, </font></font><font size="2" color="#0000ff" face="Consolas"><font size="2" color="#0000ff" face="Consolas"><font size="2" color="#0000ff" face="Consolas">string</font></font></font><font size="2" face="Consolas"><font size="2" face="Consolas"> phonenumber,
</font></font><font size="2" color="#0000ff" face="Consolas"><font size="2" color="#0000ff" face="Consolas"><font size="2" color="#0000ff" face="Consolas">string</font></font></font><font size="2" face="Consolas"><font size="2" face="Consolas"> email,
</font></font><font size="2" color="#2b91af" face="Consolas"><font size="2" color="#2b91af" face="Consolas"><font size="2" color="#2b91af" face="Consolas">ExternalOTPProvider</font></font></font><font size="2" face="Consolas"><font size="2" face="Consolas">
 externalsys, </font></font><font size="2" color="#2b91af" face="Consolas"><font size="2" color="#2b91af" face="Consolas"><font size="2" color="#2b91af" face="Consolas">CultureInfo</font></font></font><font size="2" face="Consolas"><font size="2" face="Consolas">
 culture)</font></font></h6>
<h6><font size="2" face="Consolas"><font size="2" face="Consolas">{</font></font></h6>
<h6><font size="2" color="#008000" face="Consolas"><font size="2" color="#008000" face="Consolas"><font size="2" color="#008000" face="Consolas">&nbsp;&nbsp;&nbsp; // Compute and send your TOTP code and return his value if everything goes right</font></font></font></h6>
<h6>&nbsp;&nbsp;&nbsp;&nbsp; <font size="2"><font face="Consolas">resstrings<font color="#008000"><font color="#008000"><font color="#008000"><font color="#000000">.Culture = culture;</font>
</font></font></font></font></font></h6>
<h6>&nbsp;<font size="2" color="#0000ff" face="Consolas"><font size="2" color="#0000ff" face="Consolas"><font size="2" color="#0000ff" face="Consolas">&nbsp;&nbsp;&nbsp; if</font></font></font><font size="2" face="Consolas"><font size="2" face="Consolas"> (</font></font><font size="2" color="#0000ff" face="Consolas"><font size="2" color="#0000ff" face="Consolas"><font size="2" color="#0000ff" face="Consolas">true</font></font></font><font size="2" face="Consolas"><font size="2" face="Consolas">)</font></font></h6>
<h6>&nbsp;<font size="2" color="#0000ff" face="Consolas"><font size="2" color="#0000ff" face="Consolas"><font size="2" color="#0000ff" face="Consolas">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; return</font></font></font><font size="2" face="Consolas"><font size="2" face="Consolas">
 1230;</font></font></h6>
<h6>&nbsp;<font size="2" color="#0000ff" face="Consolas"><font size="2" color="#0000ff" face="Consolas"><font size="2" color="#0000ff" face="Consolas">&nbsp;&nbsp;&nbsp; else
</font></font></font></h6>
<h6>&nbsp;<font size="2" color="#0000ff" face="Consolas"><font size="2" color="#0000ff" face="Consolas"><font size="2" color="#0000ff" face="Consolas">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; return</font></font></font><font size="2" face="Consolas"><font size="2" face="Consolas">
 0; </font></font><font size="2" color="#008000" face="Consolas"><font size="2" color="#008000" face="Consolas"><font size="2" color="#008000" face="Consolas">// return 0 if an error
</font></font></font></h6>
<h6>}</h6>
<h6>}</h6>
<p>Dont forget to update your config file with this</p>
<p><font color="#0000ff">&lt;ExternalOTPProvider Company=&quot;your company name&quot; DefaultCountryCode=&quot;US&quot; Sha1Salt=&quot;your salt&quot; FullQualifiedImplementation=&quot;Neos.IdentityServer.Multifactor.SMS.SMSCall, Neos.IdentityServer.Multifactor.SMS.Sample, Version=1.2.0.0,
 Culture=neutral, PublicKeyToken=175aa5ee756d2aa2&quot; /&gt;</font></p>
<p>And redeploy your config file with these PowerShell commands</p>
<p><font color="#0000ff">Import-AdfsAuthenticationProviderConfigurationData -Name &quot;MultiFactorAuthenticationProvider&quot; -FilePath &quot;.\configdata.xml&quot;
<br>
net stop adfssrv<br>
net start adfssrv</font></p>
<p><font face="Calibri">We hope that you can implement your extension according to you wishes and needs. feel free to tell us about your splendid connectors.</font></p>
<p>&nbsp;</p>
<p><font color="#0000ff"><font size="5" color="#000000"><strong>Configuring the Azure MFA demo
</strong></font></font></p>
<p>To use this demo, you must configure authentication multi-factor on your subscription Azure or Office 365 (AAD). Note, that this feature is subject to a payment either by user ($ 1.49 per month) or the number of queries (10 requests $ 1.49)</p>
<p>You must be administrator Global to set up MFA Azure. If you have a valid MSDN account, you can activate your subscription.</p>
<div><span id="ouHighlight__0_3TO0_2">You</span><span id="noHighlight_0.15641831697873432">
</span><span id="ouHighlight__5_10TO4_6">can</span><span id="noHighlight_0.2803847533766795">
</span><span id="ouHighlight__12_15TO8_9">of</span><span id="noHighlight_0.06329899341465583">
</span><span id="ouHighlight__17_23TO11_16">course</span><span id="noHighlight_0.2605802946210285">
</span><span id="ouHighlight__25_32TO18_20">use</span><span id="noHighlight_0.6547390736063974">
</span><span id="ouHighlight__34_35TO22_24">the</span><span id="noHighlight_0.6549082099095922">
</span><span id="ouHighlight__37_44TO26_33">solution</span><span id="noHighlight_0.7880619204076346"> provided</span><span id="noHighlight_0.009869430397831002">
</span><span id="ouHighlight__57_59TO45_46">by</span><span id="noHighlight_0.6700467561190707">
</span><span id="ouHighlight__61_69TO48_56">Microsoft</span><span id="noHighlight_0.8669000705877305">,</span><span id="noHighlight_0.6922446420867543">
</span><span id="ouHighlight__72_75TO59_60">in</span><span id="noHighlight_0.03390647467568042">
</span><span id="ouHighlight__77_78TO62_65">this</span><span id="noHighlight_0.27298200130096045">
</span><span id="ouHighlight__80_82TO67_70">case</span><span id="noHighlight_0.6476770069648111"> there is
</span><span id="ouHighlight__84_86TO81_82">no</span><span id="noHighlight_0.10484125104764524">
</span><span id="ouHighlight__88_93TO84_87">need</span><span id="noHighlight_0.30157269536396835">
</span><span id="ouHighlight__95_96TO89_90">of</span><span id="noHighlight_0.5886904848415967">
</span><span id="ouHighlight__98_102TO92_94">our</span><span id="noHighlight_0.2951134345158802">
</span><span id="ouHighlight__104_112TO96_104">component</span><span id="noHighlight_0.8386245852977856">.</span></div>
<div><span id="ouHighlight__0_103TO0_103"><a href="https://azure.Microsoft.com/es-EN/documentation/articles/multi-factor-authentication-get-started-Server/" target="_blank" rel="nofollow"><font color="#0066cc">https://azure.Microsoft.com/es-EN/documentation/articles/multi-factor-authentication-get-started-Server/</font></a></span></div>
<div>&nbsp;</div>
<div>
<div><span id="ouHighlight__0_1TO0_2">The</span><span id="noHighlight_0.5550080342314835">
</span><span id="ouHighlight__3_6TO4_7">demo</span><span id="noHighlight_0.795828628426521">
</span><span id="ouHighlight__8_14TO9_16">provided</span><span id="noHighlight_0.881137275310184">
</span><span id="ouHighlight__16_22TO18_21">uses</span><span id="noHighlight_0.3023952653820941">
</span><span id="ouHighlight__34_36TO23_25">the</span><span id="noHighlight_0.447817196638711">
</span><span id="ouHighlight__38_42TO27_29">MFA</span><span id="noHighlight_0.823809553403458">
</span><span id="ouHighlight__43_43TO31_35">Azure</span><span id="noHighlight_0.12645024113653785">
</span><span id="ouHighlight__27_29TO37_39">SDK</span><span id="noHighlight_0.6599403210299795">.
</span><span id="ouHighlight__45_48TO42_44">You</span><span id="noHighlight_0.9041766662050861">
</span><span id="ouHighlight__50_54TO46_49">must</span><span id="noHighlight_0.40719250525297895">
</span><span id="ouHighlight__56_61TO51_56">follow</span><span id="noHighlight_0.5357766255410878">
</span><span id="ouHighlight__63_65TO58_60">the</span><span id="noHighlight_0.9945173735846944">
</span><span id="ouHighlight__67_78TO62_73">explanations</span><span id="noHighlight_0.7745726577671308">
</span><span id="ouHighlight__80_88TO75_79">given</span><span id="noHighlight_0.7239965130974613">
</span><span id="ouHighlight__90_93TO81_82">in</span><span id="noHighlight_0.5111987129491158">
</span><span id="ouHighlight__95_96TO84_86">the</span><span id="noHighlight_0.2445381808181023">
</span><span id="ouHighlight__103_109TO88_96">following</span><span id="noHighlight_0.8755003497588268">
</span><span id="ouHighlight__98_101TO98_101">link</span><span id="noHighlight_0.23914177797054353">:</span><span id="noHighlight_0.7163472039225507">
</span><span id="ouHighlight__113_201TO104_192"><a href="https://azure.microsoft.com/en-us/documentation/articles/multi-factor-authentication-sdk/" target="_blank" rel="nofollow"><font color="#0066cc">https://azure.microsoft.com/en-us/documentation/articles/multi-factor-authentication-sdk/</font></a></span></div>
<div>&nbsp;</div>
</div>
<p>Once Azure configured, as well as the recovery of the SDK (asp.net).</p>
<p>Take your client certificate from SDK (aka: &quot;c:\\cert_key.p12&quot;) and install it in the machine certificate store with the password in the provided source pf_auth.cs (CERT_PASSWORD)</p>
<p>In this file, please retrieve the values of the following constants:</p>
<p>private const string LICENSE_KEY = &quot;Your license key&quot;;</p>
<p>private const string GROUP_KEY = &quot;Your group key&quot;;</p>
<p>private const string CERT_PASSWORD = &quot;client certificate password&quot;;</p>
<p>&nbsp;</p>
<p>Next, modify the config file of the ADFS server. and change values according your Azure account</p>
<blockquote>
<p><font color="#008000">&lt;ExternalOTPProvider Company=&quot;your company description&quot; DefaultCountryCode=&quot;FR&quot; Sha1Salt=&quot;yoursalt&quot; FullQualifiedImplementation=&quot;Neos.IdentityServer.Multifactor.SMS.SMSCall, Neos.IdentityServer.Multifactor.SMS.Azure, Version=1.2.0.0,
 Culture=neutral, PublicKeyToken=175aa5ee756d2aa2'&quot; &gt;<br>
&lt;Parameters&gt;<br>
&lt;![CDATA[LICENSE_KEY = &quot;YOUR_LICENCE_KEY&quot;, GROUP_KEY = &quot;YOUR_GROUP_KEY&quot;, CERT_THUMBPRINT = &quot;YOUR_CERT_THUMBPRINT&quot;]]&gt;<br>
&lt;/Parameters&gt;<br>
&lt;/ExternalOTPProvider&gt;</font></p>
</blockquote>
<div><span id="noHighlight_0.056318494923770945">You will notice that the example does not use the certificate that is stored on disk as in the SDK, it's not very secure...
</span></div>
<div>so you need to retrieve the thumbprint of the certificate when this one will be deployed correctly in the certificate store.</div>
<p><font color="#000000">You&rsquo;re Done !</font></p>
<h2><font color="#000000"><font style="font-weight:bold">ADFS Additional Tasks</font></font></h2>
<p>On the primary federation server of the farm only, launch a PowerShell instance as administrator</p>
<p><font color="#0000ff"><font color="#000000"># Add Additional Authentication Rules for OAuth or Application like Outlook, Web Services etc...<br>
</font>Get-AdfsAdditionalAuthenticationRule<br>
$rp = Get-AdfsRelyingPartyTrust &ndash;Name &quot;Microsoft Office 365 Identity Platform&quot;&nbsp;&nbsp; # your RelyingParty<br>
$MfaClaimRule = 'c:[Type == &quot;<a href="http://schemas.microsoft.com/ws/2012/01/insidecorporatenetwork">http://schemas.microsoft.com/ws/2012/01/insidecorporatenetwork</a>&quot;, Value == &quot;false&quot;] &amp;&amp; d:[Type == &quot;<a href="http://schemas.microsoft.com/2012/01/requestcontext/claims/x-ms-endpoint-absolute-path">http://schemas.microsoft.com/2012/01/requestcontext/claims/x-ms-endpoint-absolute-path</a>&quot;,
 Value =~ &quot;(/adfs/ls)|(/adfs/oauth2)&quot;] =&gt; issue(Type = &quot;<a href="http://schemas.microsoft.com/ws/2008/06/identity/claims/authenticationmethod">http://schemas.microsoft.com/ws/2008/06/identity/claims/authenticationmethod</a>&quot;, Value = &quot;<a href="http://schemas.microsoft.com/claims/multipleauthn&quot;);'">http://schemas.microsoft.com/claims/multipleauthn&quot;);'</a><br>
Set-AdfsRelyingPartyTrust &ndash;TargetRelyingParty $rp &ndash;AdditionalAuthenticationRules $MfaClaimRule</font></p>
<p><font color="#000000"># Other Stuff<br>
</font><font color="#0000ff">Set-AdfsAdditionalAuthenticationRule &ndash;TargetRelyingParty $rp -AdditionalAuthenticationRules 'c:[Type == &quot;</font><a href="http://schemas.microsoft.com/2012/01/requestcontext/claims/x-ms-endpoint-absolute-path">http://schemas.microsoft.com/2012/01/requestcontext/claims/x-ms-endpoint-absolute-path</a><font color="#0000ff">&quot;,
 Value =~ &quot;(/adfs/ls)|(/adfs/oauth2)&quot;] =&gt; issue(Type =</font> &quot;<a href="http://schemas.microsoft.com/ws/2008/06/identity/claims/authenticationmethod">http://schemas.microsoft.com/ws/2008/06/identity/claims/authenticationmethod</a><font color="#0000ff">&quot;,
 Value = &quot;</font><a href="http://schemas.microsoft.com/claims/multipleauthn&quot;);'">http://schemas.microsoft.com/claims/multipleauthn&quot;);'</a></p>
<p>#Change Globally authentication rules, not only for a RL</p>
<p><font color="#0000ff">Set-AdfsAdditionalAuthenticationRule -AdditionalAuthenticationRules 'c:[Type == &quot;</font><a href="http://schemas.microsoft.com/2012/01/requestcontext/claims/x-ms-endpoint-absolute-path">http://schemas.microsoft.com/2012/01/requestcontext/claims/x-ms-endpoint-absolute-path</a><font color="#0000ff">&quot;,
 Value =~ &quot;(/adfs/ls)|(/adfs/oauth2)&quot;] =&gt; issue(Type = &quot;</font><a href="http://schemas.microsoft.com/ws/2008/06/identity/claims/authenticationmethod">http://schemas.microsoft.com/ws/2008/06/identity/claims/authenticationmethod</a><font color="#0000ff">&quot;,
 Value = &quot;</font><a href="http://schemas.microsoft.com/claims/multipleauthn&quot;);'">http://schemas.microsoft.com/claims/multipleauthn&quot;);'</a></p>
<p># Clear all additional authentication rules<br>
<font color="#0000ff">Set-AdfsAdditionalAuthenticationRule -AdditionalAuthenticationRules $null</font></p>
<h2><font style="font-weight:bold">Some Screen Shots</font></h2>
<p>See <a href="https://adfsmfa.codeplex.com/wikipage?title=Screen%20Shots">ScreenShots</a></p>
</div><div class="ClearBoth"></div>