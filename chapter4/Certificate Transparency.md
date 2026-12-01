# 🔒 Certificate Transparency

## 🔙 Navigation
← Back to [[Reconnaissance Phase]]
← Main: [[Chapter 4 - Modern Red Team Methodology and Tools]]

## 📖 Overview
Certificates issued for applications typically contain the name of the organization, which can be leveraged to identify issued certificates from that name. The information associated with certificates are available to the public as an openly available audit system to review certificates, prevent certificate authorities (CA) from distributing certificates for a specific domain without authorization, and identify fraudulent certificates when applicable.

## 🎯 Intelligence Gathering Benefits
**Certificate Analysis Provides**:
- **🏢 Organization Identification**: Company name and domain associations
- **🌐 Domain Discovery**: Additional subdomains and services
- **📅 Timeline Information**: Certificate issuance and expiration dates
- **🔍 Infrastructure Mapping**: External-facing applications and services

## 🔧 Tools and Resources
**Primary Resource**:
- **🔍 crt.sh**: Query domain names or organization names for certificate information

*[Space for Figure 4-2: Sample certificate query for Instagram.com]*

## 🎯 Reconnaissance Strategy
**Certificate Transparency Usage**:
- **🔍 Domain Enumeration**: Discover unknown subdomains and services
- **📊 Attack Surface Mapping**: Identify all external-facing applications
- **🎯 Target Prioritization**: Focus on high-value or vulnerable services
- **📅 Timeline Analysis**: Understand infrastructure changes and updates

## 💡 Operational Value
- **📊 Comprehensive Discovery**: Find domains not discovered through DNS
- **🕒 Historical Intelligence**: Track infrastructure changes over time
- **🎯 Priority Targeting**: Focus on recently issued certificates
- **🔍 Validation**: Cross-reference with other reconnaissance findings

## 🔗 Related Components
- [[DNS Reconnaissance Tools]] - Cross-validation
- [[ASN and Network Mapping]] - Infrastructure context
- [[Microsoft 365 Intelligence]] - Cloud service correlation
