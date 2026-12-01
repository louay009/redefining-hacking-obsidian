# 🛡️ Payload and Evasion

## 🔙 Navigation
← Back to [[Initial Access Phase]]
← Main: [[Chapter 4 - Modern Red Team Methodology and Tools]]

## 📖 Overview
Before utilizing initial access methods with payloads, establish C2 infrastructure, test payloads against target EDR solutions, prepare multiple payload variants, and plan evasion techniques.

## 🔥 Recommended Tool Combination

### 🦅 ScareCrow Framework
**ScareCrow** 🎭
- **🔗 Repository**: [ScareCrow](https://github.com/Tylous/ScareCrow) by Tyl0us
- **🎯 Purpose**: Payload generation framework for side-loading into Windows processes
- **⚡ Success Rate**: Extremely successful against top EDRs

#### 🌟 ScareCrow Features
- **🪝 EDR Unhooking**: Multiple techniques including custom syscalls
- **🎯 Execution Methods**: Configurable APIs and loader types
- **🔐 Encryption**: Multiple encryption method options
- **📜 Certificate Signing**: Fake certificate signing capability
- **🏢 Domain Checks**: IsDomainJoined calls to avoid sandboxing
- **🔧 Customization**: Extensive configuration options

### 🔧 Mangle Tool
**Mangle** 🗜️
- **🔗 Repository**: [Mangle](https://github.com/Tylous/Mangle) by Tyl0us
- **🎯 Purpose**: File manipulation for payload evasion
- **⚙️ Functions**:
  - **📏 Size Inflation**: Add 250MB+ to bypass scanner limits
  - **🧹 IOC Removal**: Strip indicators of compromise
  - **💾 Memory Evasion**: Bypass in-memory scanners

## 🛠️ Alternative Payload Tools

### 📦 Other Shellcode Obfuscation Tools
- **PackMyPayload** 📦: [mgeeky/PackMyPayload](https://github.com/mgeeky/PackMyPayload)
- **RustPacker** 🦀: [Nariod/RustPacker](https://github.com/Nariod/RustPacker)
- **Hades** 🔥: [f1zm0/hades](https://github.com/f1zm0/hades)
- **Freeze (Go)** 🧊: [Tylous/Freeze](https://github.com/Tylous/Freeze)
- **Freeze.rs (Rust)** 🦀: [Tylous/Freeze.rs](https://github.com/Tylous/Freeze.rs)

## 📦 Payload Delivery Methods

### 💼 Advanced Installer
**Advanced Installer** 🏗️
- **🌐 Website**: [advancedinstaller.com](https://www.advancedinstaller.com/)
- **✅ Legitimacy**: Legitimate administrative tool
- **🎯 Red Team Use**: Pack payloads inside MSI installers
- **🌟 Benefits**:
  - **🏷️ User Trust**: Appears more reputable to users
  - **🎨 Customization**: Customizable MSI appearance
  - **👥 Familiarity**: Familiar to system administrators

### 📁 7-Zip Compression
**7-Zip** 📦
- **🌐 Website**: [7-zip.org](https://www.7-zip.org/)
- **🎯 Red Team Use**: Compress payloads into zip files
- **🔥 Evasion Benefit**: Extraction bypasses Mark of the Web
- **📋 Requirement**: Target organization must use 7-Zip

## 🏗️ MSI Package Setup Process
1. **🚀 Launch**: Open Advanced Installer
2. **📁 Project Type**: Navigate to Simple Installer Project
3. **📂 File Management**: Go to Files and Folders section
4. **📎 Payload Addition**: Add malicious file to Application Folder
5. **🎨 Customization**: Configure MSI appearance and behavior

## 🔗 Related Components
- [[Initial Access Phase]] - Deployment context
- [[Proxy and Traffic Management]] - C2 communication
- [[Social Engineering Methods]] - Delivery mechanisms
