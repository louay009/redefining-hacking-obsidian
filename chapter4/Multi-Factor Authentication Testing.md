# 🛡️ Multi-Factor Authentication Testing

## 🔙 Navigation
← Back to [[Initial Access Phase]]
← Main: [[Chapter 4 - Modern Red Team Methodology and Tools]]

## 📖 Overview
Multi-factor authentication (MFA) testing identifies services that may still support single-factor authentication or have MFA bypass vulnerabilities, providing potential entry points for red team operations.

## 🔧 Primary Tool: MFASweep

### 🧹 MFASweep Details
- **🔗 Repository**: [MFASweep](https://github.com/dafthack/MFASweep) by dafthack
- **🎯 Purpose**: Identify single-factor vs multi-factor authentication status
- **⚙️ Function**: Tests authentication requirements across Microsoft services

### 🌐 Supported Services
- **📊 Microsoft Graph API**: Core Microsoft 365 services
- **☁️ Azure Service Management API**: Azure resource management
- **📧 Exchange Web Services**: Email system access
- **🌍 Microsoft 365 Web Portal**: Web-based access
- **📱 Active Sync**: Mobile device synchronization
- **🏢 ADFS (Active Directory Federation Services)**: Federated authentication

## ⚠️ Operational Considerations

### 🎯 Testing Strategy
- **✅ Credential Validation**: Ensure accurate credentials to avoid lockouts
- **🔄 Multiple Authentication**: Tool may authenticate multiple times
- **🎯 Target Focus**: Prioritize services showing single-factor access
- **📊 Documentation**: Record services lacking MFA enforcement

### 🛡️ Bypass Techniques
- **📱 Legacy Applications**: Older apps may lack MFA support
- **🔧 API Endpoints**: Some APIs may not enforce MFA
- **📞 Phone-Based Access**: Voice systems may have different requirements
- **🌐 Web Portals**: Different portals may have varying security levels

## 🎯 Attack Scenarios

### 🔑 Single-Factor Exploitation
- **📧 Email Access**: Direct mailbox compromise
- **☁️ Cloud Resources**: Azure service manipulation
- **📊 Data Extraction**: Information gathering from services
- **🔄 Lateral Movement**: Using compromised accounts for further access

### 📊 Intelligence Gathering
- **🏢 Service Mapping**: Identify all accessible services
- **🔒 Security Posture**: Assess MFA implementation maturity
- **🎯 Attack Surface**: Map potential entry points
- **📋 Compliance Gaps**: Document security policy violations

## 🔗 Related Components
- [[Username and Credential Tools]] - Credential acquisition
- [[Microsoft 365 Intelligence]] - Service enumeration
- [[Password Spraying Execution]] - Credential validation
- [[Mobile Device Management Attacks]] - Alternative entry points
