# 📄 Metadata Analysis

## 🔙 Navigation
← Back to [[Reconnaissance Phase]]
← Main: [[Chapter 4 - Modern Red Team Methodology and Tools]]

## 📖 Overview
An often-overlooked area of recon is digging into publicly available documents that contain metadata. Metadata within documents can contain username schema, domain information, software types and versions, and also potential hostnames. Additionally, you might come across some juicy documents from time to time.

## 🛠️ Tools

### 🐍 Pymeta
- **🔗 Repository**: [pymeta](https://github.com/m8sec/pymeta) by m8sec
- **🎯 Purpose**: Automates metadata discovery process
- **📚 Based on**: dafthack's [PowerMeta](https://github.com/dafthack/PowerMeta)
- **📂 Supported Types**: pdf, xls, xlsx, csv, doc, docx, ppt, pptx
- **📝 Example**: Using pymeta.py with target Instagram.com

## 💎 Intelligence Extraction
**Metadata Can Reveal**:
- **👤 Username Schema**: Organization's naming conventions
- **🌐 Domain Information**: Internal domain structures
- **💻 Software Types**: Applications and versions in use
- **🖥️ Hostnames**: Internal infrastructure details
- **📄 Sensitive Documents**: Potentially valuable information

## 🎯 Operational Value
- **🏗️ Infrastructure Mapping**: Understand internal systems
- **👥 User Enumeration**: Discover valid usernames
- **🎯 Target Selection**: Identify high-value individuals
- **🛡️ Security Assessment**: Evaluate information leakage

## 📊 Analysis Strategy
1. **🔍 Document Discovery**: Find publicly available documents
2. **📂 File Collection**: Gather various document types
3. **🧪 Metadata Extraction**: Use automated tools like Pymeta
4. **📋 Intelligence Compilation**: Organize discovered information
5. **🎯 Attack Planning**: Leverage findings for further attacks

## 🔗 Related Components
- [[Username and Credential Tools]] - Username validation
- [[DNS Reconnaissance Tools]] - Domain correlation
- [[Social Engineering]] - Information leveraging
