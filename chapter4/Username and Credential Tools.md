# 👤 Username and Credential Tools

## 🔙 Navigation
← Back to [[Reconnaissance Phase]]
← Main: [[Chapter 4 - Modern Red Team Methodology and Tools]]

## 📖 Overview
An important step of recon is identifying the username schema of the organization you're targeting and compiling a list to begin validating the users.

## 🔧 Username Collection Tools

### 📧 Hunter.io
- **🌐 Website**: [Hunter.io](https://hunter.io)
- **🎯 Purpose**: Identify email patterns for target organizations
- **📊 Output**: Email schema patterns and individual addresses

### 🕷️ NameSpi
- **🔗 Repository**: [NameSpi](https://github.com/waffl3ss/NameSpi) by waffl3ss
- **📊 Data Sources**: Hunter.io, PhoneBook, LinkedIn, USStaff
- **🌟 Features**: Compiles statistically likely usernames based on schema
- **🔓 Special Feature**: LinkedIn bypass using `-lir` option
- **📤 Output**: Username lists for password spraying or phishing

## ✅ Username Validation

### 🚪 KnockKnock
- **🔗 Repository**: [KnockKnock](https://github.com/optiv/KnockKnock) by waffl3ss
- **🎯 Purpose**: Username validation against OneDrive and Microsoft Teams endpoints
- **🔍 Method**: Passive enumeration through API responses

## 🤝 Microsoft Teams API Exploitation
**API Endpoint**:
```
https://teams.microsoft.com/api/mt/emea/beta/users/<username>@<domain>/externalsearchv3?includeTFLUsers=true
```

### 📡 Response Code Analysis
- **🚫 403**: Valid user, cannot communicate outside organization
- **✅ 200 with JSON**: Valid user, can communicate externally  
- **❌ 200 empty**: Invalid user

### 🔑 Authentication Requirements
- **🎟️ Bearer Token**: Microsoft Teams authentication token required
- **🍪 Location**: Found in browser cookies for `.teams.microsoft.com`
- **🏷️ Format**: JSON Web Token (JWT)
- **🛡️ Purpose**: Microsoft Identity Platform authentication/authorization

## 🔐 Password Spraying Preparation
**Best Practices**:
1. **✅ User Validation**: Verify usernames before password attempts
2. **⏰ Timing Strategy**: Wait at least 2 hours between attempts
3. **🔄 IP Rotation**: Use proxy services like Bright Data
4. **🎯 Platform Selection**: Target appropriate endpoints based on recon

## 🔗 Related Components
- [[Microsoft 365 Intelligence]] - Authentication architecture
- [[Proxy and Traffic Management]] - Attack traffic routing
- [[Metadata Analysis]] - Username discovery
- [[Initial Access Phase]] - Credential exploitation
