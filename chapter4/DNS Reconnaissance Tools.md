# 🌐 DNS Reconnaissance Tools

## 🔙 Navigation
← Back to [[Reconnaissance Phase]]
← Main: [[Chapter 4 - Modern Red Team Methodology and Tools]]

## 📖 Overview
Domain Name Service (DNS) provides an excellent avenue for mapping a target's attack surface to identify assets related to an organization. Once you have an idea of the domains associated with an organization, digging into the subdomains will be useful to identify externally facing applications.

## 🛠️ Core Tools

### 🔍 Subfinder
- **🔗 Repository**: [subfinder](https://github.com/projectdiscovery/subfinder) by Project Discovery
- **🎯 Purpose**: Subdomain enumeration through passive enumeration
- **📝 Reference**: Example 4-3 shows available options
- **⚡ Method**: Identifies subdomains associated with domains

### 🛠️ DNSx
- **🔗 Repository**: [dnsx](https://github.com/projectdiscovery/dnsx) by Project Discovery
- **🎯 Purpose**: DNS toolkit used for DNS querying
- **📚 Functionality**: Comprehensive DNS analysis capabilities

### 🌐 HTTPX
- **🔗 Repository**: [httpx](https://github.com/projectdiscovery/httpx) by Project Discovery
- **📚 Library**: Leverages the retryablehttp library
- **🔄 Reliability**: Ensures reliable results by automatically retrying failed requests
- **⏱️ Backoff**: Uses exponential backoff strategy
- **💡 Use Case**: Sift through target lists for potential web applications

## 🎯 Workflow
1. **🔍 Domain Identification**: Start with known organizational domains
2. **📊 Subdomain Enumeration**: Use Subfinder for passive discovery
3. **🧪 DNS Analysis**: Apply DNSx for detailed DNS queries
4. **🌐 Web Analysis**: Utilize HTTPX to identify web applications
5. **📋 Documentation**: Record all discovered assets

## 🔗 Related Tools
- [[Certificate Transparency]] - Cross-reference findings
- [[ASN and Network Mapping]] - Infrastructure context
- [[Microsoft 365 Intelligence]] - Cloud service discovery
