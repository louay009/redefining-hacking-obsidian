# 🔮 Mythic Usage

## 📖 Overview
This guide provides step-by-step instructions for configuring and deploying Mythic C2 framework in operational environments, including certificate management, profile customization, and payload generation.

## 🚀 Initial Setup and Login

### 🔐 Web Interface Access
**Access URL**: https://127.0.0.1:7443

**Authentication**:
- 👤 **Username**: mythic_admin
- 🔑 **Password**: Located in `.env` file within Mythic directory
- 📁 **Path**: `./Mythic/.env`

![[page136_img1.jpeg]]

## ⚙️ C2 Profile Configuration

### 📡 Accessing Agent & C2 Settings
**Navigation Steps**:
1. 🖱️ Navigate to **Agents & C2** section (left panel)
2. 🔧 Select your C2 profile for configuration
3. 📝 Prepare to edit profile parameters

![[page137_img1.jpeg]]

### 🔒 Certificate Management

#### 📋 Certificate File Updates
**Required Files**:
- 🔐 **fullchain.pem**: Full certificate chain
- 🔑 **privkey.pem**: Private key file

**Configuration Process**:
1. 📋 Click the **Clipboard icon** in profile settings
2. 📝 Edit certificate files with your domain certificates
3. 📂 Copy from: `/etc/letsencrypt/live/yourdomain.com/fullchain.pem`
4. 📝 Paste into: **fullchain.pem** field
5. 📂 Copy from: `/etc/letsencrypt/live/yourdomain.com/privkey.pem`  
6. 📝 Paste into: **privkey.pem** field

![[page139_img1.jpeg]]

## 🎯 Profile Customization

### 🔧 Avoiding Default Configurations
**Critical Security Practice**: Never use default settings in operational environments

### 🌐 Server Header Configuration
**Example: Microsoft IIS Simulation**

![[page140_img1.jpeg]]
```
**📋 Configuration JSON Example**:
```json
{
	"instances": [
		{
			"ServerHeaders": {
				"Server": "Microsoft-IIS/10.0",
				"Cache-Control": "max-age=0, no-cache",
				"Pragma": "no-cache",
				"Connection": "keep-alive",
				"Content-Type": "text/html; charset=utf-8"
			},
			"port": 443,
			"key_path": "privkey.pem",
			"cert_path": "fullchain.pem",
			"debug": false,
			"use_ssl": true
		}
	]
}
```

### 🔧 Configuration Parameters Explained

#### 🌐 Server Headers
- **🏢 Server**: `Microsoft-IIS/10.0` - Mimics legitimate IIS server
- **📊 Cache-Control**: `max-age=0, no-cache` - Prevents caching
- **🔄 Pragma**: `no-cache` - HTTP/1.0 cache control
- **🔗 Connection**: `keep-alive` - Maintains persistent connections
- **📄 Content-Type**: `text/html; charset=utf-8` - Standard web content type

#### 🔒 SSL Configuration
- **🚪 Port**: `443` - Standard HTTPS port
- **🔑 Key Path**: `privkey.pem` - Private key file reference
- **📜 Cert Path**: `fullchain.pem` - Certificate chain reference
- **🛡️ SSL**: `true` - Forces encrypted communications
- **🐛 Debug**: `false` - Disables debug mode for operations

## 🔄 Profile Deployment

### ⚡ Applying Configuration Changes
**Required Steps**:
1. 🛑 **Stop** current C2 profile
2. ⚙️ **Apply** configuration changes
3. ▶️ **Start** profile with new settings
4. ✅ **Verify** changes took effect

![[page141_img1.jpeg]]

## 🧪 Traffic Flow Testing

### 🌐 CDN Endpoint Verification
**Test Command**:
```bash
curl -I https://examplenameplaceholder.azureedge.net
```

**Expected Response**:
```http
HTTP/2 405
date: Sun, 23 Jun 2024 20:20:25 GMT
content-type: text/plain
content-length: 22
x-azure-ref: <snipped>
x-fd-int-roxy-purgeid: 0
x-cache: TCP_MISS
```

### 📊 Response Analysis
- **🚫 405 Status**: Method Not Allowed (expected for test)
- **✅ Traffic Flow**: Indicates end-to-end connectivity
- **🌐 CDN Headers**: Confirms traffic routing through CDN
- **📡 Cache Status**: Shows CDN processing

## 🎯 Payload Generation

### 🚀 Agent Selection and Configuration
**Target Configuration**:
- **🎯 Payload Type**: Apollo agent
- **📤 Output Format**: Windows executable (winexe)
- **🔧 Customization**: Operator-defined command set

![[page144_img1.jpeg]]

### ⚙️ Command Customization
**Operator Control**:
- ✅ **Add Commands**: Include specific operational capabilities
- ❌ **Remove Commands**: Exclude unnecessary functions
- 🎯 **Tailored Approach**: Match engagement requirements
- 📦 **Optimized Payload**: Minimize detection surface

### 📥 Payload Download
**Final Steps**:
1. ⚙️ **Configure** agent parameters
2. 🔧 **Customize** command set
3. 🏗️ **Generate** payload
4. 📥 **Download** executable file

## ⚠️ Operational Security Considerations

### 🚨 Critical OPSEC Warning
> **⚠️ IMPORTANT**: In real operational scenarios, additional security measures are essential:

#### 🔧 Agent Modification Requirements
- **🚨 Signature Evasion**: Default agents are heavily signatured by EDR systems
- **🛠️ Customization**: Extensive modifications required for operational use
- **🔄 Obfuscation**: Implement advanced hiding techniques
- **🛡️ Endpoint Bypass**: Additional protections needed for modern security controls

#### 🔮 Shellcode Obfuscation
- **📚 Future Reference**: Chapter 4 covers advanced obfuscation techniques
- **🎯 Necessity**: Required for bypassing endpoint protection
- **🔧 Implementation**: Multiple obfuscation methods available
- **🛡️ Detection Avoidance**: Critical for operational success

## 🎯 Best Practices Summary

### ✅ Configuration Checklist
- 🔒 **SSL Certificates**: Use legitimate, properly configured certificates
- 🎭 **Header Mimicking**: Simulate legitimate web servers
- 🚫 **Default Avoidance**: Never use default configurations
- 🧪 **Traffic Testing**: Verify end-to-end connectivity
- 🔧 **Agent Customization**: Tailor payloads to specific needs

### 🛡️ Security Reminders
- 🚨 **Signature Awareness**: Default configurations are detected
- 🔄 **Regular Updates**: Keep profiles and techniques current
- 📊 **Monitoring**: Continuously verify operational security
- 🎯 **Objective Focus**: Align configuration with engagement goals

## 🔗 Related Topics
- [[Mythic Framework]] - Framework overview and capabilities
- [[Mythic Community Profiles]] - Available communication profiles
- [[Infrastructure Security]] - Securing C2 infrastructure
- [[HTTPS Communication]] - Secure communication implementation

## ⬅️ Navigation
← Back to [[Mythic Framework]]
