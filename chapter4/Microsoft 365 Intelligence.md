# 🏢 Microsoft 365 Intelligence

## 🔙 Navigation
← Back to [[Reconnaissance Phase]]
← Main: [[Chapter 4 - Modern Red Team Methodology and Tools]]

## 📖 Overview
A useful trick to identify an organization's SSO provider is to query its user realm with Microsoft. Most organizations leverage Microsoft 365 (M365), which can be used to your advantage for collecting intel to determine whether an organization is managed or federated.

## 🔧 Tools and Methods

### 🛠️ O365 Realm Information
**o365-realminfo**:
- **🔗 Repository**: [o365-realminfo](https://github.com/eth3real/o365-realminfo/blob/main/o365-realminfo.sh) by eth3real
- **🎯 Purpose**: Query user realm to identify whether an organization is managed or federated
- **📋 Usage**: Quick bash script for realm queries

## 📊 Response Analysis

### 🏷️ NameSpaceType Indicators
- **🔧 Managed**: Organization is managed by M365
- **🤝 Federated**: Organization has a federated Active Directory  
- **❓ Unknown**: No record for the organization

### 🔍 Authentication Architecture
- **Federated Domains**: Use organization's local AD infrastructure
- **Managed Domains**: Use authentication through M365

## 💡 Intelligence Value
- **🎯 Authentication Strategy**: Understand target's auth infrastructure
- **🔑 Attack Vector Selection**: Choose appropriate credential attacks
- **📊 Infrastructure Mapping**: Identify cloud vs. on-premise setup
- **🛡️ Security Posture**: Assess authentication security maturity

## 🎯 Tactical Applications
- **Password Spraying**: Target appropriate authentication endpoints
- **Social Engineering**: Tailor approaches based on auth setup
- **Initial Access**: Focus efforts on correct infrastructure
- **Persistence Planning**: Understand environment architecture

## 🔗 Related Components
- [[Username and Credential Tools]] - Authentication targeting
- [[DNS Reconnaissance Tools]] - Domain validation
- [[Initial Access Phase]] - Authentication exploitation
