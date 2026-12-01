# 🔑 Password Spraying Execution

## 🔙 Navigation
← Back to [[Initial Access Phase]]
← Main: [[Chapter 4 - Modern Red Team Methodology and Tools]]

## 📖 Overview
Password spraying is a targeted attack method where you attempt the same password against multiple user accounts, reducing the likelihood of account lockouts while maximizing the chance of finding weak credentials.

## 🎯 Core Strategy
Target multiple users simultaneously with the same individual password, rather than trying multiple passwords against a single user account.

## ⚡ Best Practices

### ✅ Pre-Execution Requirements
1. **👤 User Validation**: Perform username validation before password attempts
2. **📊 Target Platform**: Identify optimal authentication endpoints
3. **🔄 Infrastructure Setup**: Configure proxy rotation capabilities
4. **📋 Documentation**: Prepare tracking and logging systems

### ⏰ Timing Strategy
- **🕒 Interval Spacing**: Wait at least 2 hours between password attempts
- **📅 Schedule Planning**: Consider business hours and user activity
- **🚫 Lockout Avoidance**: Monitor for account lockout policies
- **📊 Success Tracking**: Document successful authentications immediately

### 🔄 Traffic Management
- **🏠 Residential Proxies**: Use Bright Data for IP rotation
- **🌐 Geographic Distribution**: Spread attempts across different regions
- **📊 Rate Limiting**: Respect target's rate limiting mechanisms
- **🔍 Monitoring**: Watch for defensive responses

## 🎯 Target Platform Selection

### 🔵 Azure Active Directory
- **🌐 Login Portals**: office.com, portal.azure.com
- **📧 Exchange Online**: Outlook Web Access
- **📊 SharePoint**: Document repositories
- **🤝 Teams**: Collaboration platform access

### 📱 Mobile Device Management
- **🛡️ VMware AirWatch**: Enterprise mobility endpoints
- **📱 Microsoft Intune**: Cloud-based device management
- **🏢 Ivanti MobileIron**: Mobile management platforms
- **🍊 Citrix XenMobile**: Enterprise mobility solutions

### 🌐 Web Applications
- **🔐 VPN Portals**: Remote access gateways
- **🎯 SSO Providers**: Single sign-on systems
- **📊 Custom Applications**: Organization-specific portals
- **📧 Webmail**: Email system access points

## 🔧 Execution Tools

### 🎯 Specialized Tools
- **KnockKnock**: Username validation (OneDrive/Teams endpoints)
- **MFASweep**: MFA bypass identification
- **Dauthi**: MDM platform targeting
- **Custom Scripts**: Tailored automation solutions

### 📊 Password Lists
- **🏢 Organization-Specific**: Company name variations
- **📅 Seasonal**: Current year, season-based passwords
- **🎯 Common Patterns**: Password123, Summer2024, etc.
- **🔍 Leaked Credentials**: Previously compromised passwords

## 🛡️ Operational Security

### 🥷 Stealth Techniques
- **🔄 IP Rotation**: Constant proxy switching
- **⏰ Random Timing**: Vary attempt intervals
- **📊 Success Handling**: Immediately stop attempts on success
- **🚫 Error Monitoring**: Watch for defensive triggers

### 📋 Documentation
- **✅ Successful Logins**: Credential pairs that work
- **🚫 Locked Accounts**: Users triggering lockouts
- **📊 Platform Responses**: Different authentication behaviors
- **⏰ Timing Data**: Optimal attack windows

## 🔗 Related Components
- [[Username and Credential Tools]] - Target acquisition
- [[Multi-Factor Authentication Testing]] - Authentication bypass
- [[Mobile Device Management Attacks]] - Alternative platforms
- [[Proxy and Traffic Management]] - Traffic obfuscation
