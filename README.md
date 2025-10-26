# Orangecat_BlockUpload - Emergency Mitigation for CVE-2025-54236 (SessionReaper)

## ⚠️ Critical Security Notice

This module provides **partial emergency protection** against CVE-2025-54236 (SessionReaper), one of the most severe Magento vulnerabilities ever discovered. This vulnerability allows unauthenticated attackers to achieve Remote Code Execution (RCE) and take complete control of your store.

**⚠️ IMPORTANT LIMITATION:** This module **ONLY blocks the frontend controller endpoint** (`/customer/address_file/upload`). It does **NOT** block REST API or GraphQL attack vectors, which are the primary methods used by attackers.

**This module should be considered an INCOMPLETE and LAST RESORT solution.** We strongly recommend using Web Application Firewall (WAF) rules instead, such as those provided by Cloudflare, AWS WAF, or other security services, which can block ALL attack vectors.

## 🎯 What is CVE-2025-54236 (SessionReaper)?

SessionReaper is a critical improper input validation vulnerability (CVSS 9.1) affecting Adobe Commerce and Magento Open Source. Despite Adobe releasing patches in September 2025, active exploitation began in October 2025, with over 250 stores compromised in the first 24 hours.

## 🔓 How the Attack Works

The SessionReaper exploit follows this sequence:

### Complete Attack Chain:
```
1. Initial Reconnaissance
   ↓
2. Create Guest Cart Session
   POST /rest/V1/guest-carts
   → Attacker obtains a valid session ID (PHPSESSID)
   ↓
3. Upload Malicious Session File
   POST /customer/address_file/upload  ← [THIS MODULE BLOCKS THIS]
   ↓
4. Trigger Deserialization via REST API
   PUT /rest/V1/guest-carts/{cartId}/order  ← [THIS MODULE DOES NOT BLOCK]
   Cookie: PHPSESSID=XXXX
   Body: {
     "paymentMethod": {
       "paymentData": {
         "context": {
           "urlBuilder": {
             "session": {
               "sessionConfig": {
                 "savePath": "pub/media/"
               }
             }
           }
         }
       }
     }
   }
   ↓
5. PHP Session Handler Loads Malicious File
   → session_start() reads var/session/sess_XXXX or media/customer_address/s/e/sess_XXXX
   → unserialize() processes malicious objects
   → Magic methods __wakeup() and __destruct() execute
   ↓
6. Gadget Chain Execution
   → sessionConfig->savePath redirects session storage
   → urlBuilder chain manipulates file paths
   → Writes backdoor to web-accessible location
   ↓
7. Backdoor Deployed
   → Example: pub/media/exploit.php created
   → Contains webshell code (eval, system, shell_exec)
   ↓
8. Persistent Access Established
   → Attacker executes: https://yourstore.com/media/exploit.php?cmd=whoami
   → Can steal customer data, inject payment skimmers
   → Maintains access even after patching
```

## 📦 Installation

### Requirements:
- Magento 2.4.x
- PHP 7.4 or higher

### Manual Installation:
```bash

# 1. Copy module files
# app/code/
# └─────── Orangecat/
#          └──BlockUpload/
#             ├── registration.php
#             ├── etc/
#             │   ├── module.xml
#             │   └── di.xml
#             └── Controller/
#                 └── Address/
#                     └── File/
#                         └── Upload.php

# 3. Enable module
php bin/magento module:enable Orangecat_BlockUpload

# 4. Run upgrade
php bin/magento setup:upgrade

# 5. Compile (production mode)
php bin/magento setup:di:compile

# 6. Clear cache
php bin/magento cache:flush

# 7. Verify module is active
php bin/magento module:status Orangecat_BlockUpload
```


### Module Structure:
```
app/code/Orangecat/BlockUpload/
├── registration.php
├── etc/
│   ├── module.xml
│   └── di.xml (contains preference override)
└── Controller/
    └── Address/
        └── File/
            └── Upload.php (replacement controller)

```

### Check Logs:
```bash
# Monitor blocked frontend attempts only
tail -f var/log/sessionreaper_blocked.log

# Example log entry:
# 2025-10-26T14:01:49+00:00 INFO (6): Blocked upload attempt from IP: 192.168.1.100
```
## 🔐 Additional REQUIRED Security Measures

**This module alone is NOT sufficient protection.** You MUST also:

### 1. Scan for Existing Compromise
```bash
# Check for suspicious session files with serialized objects
find . -name "sess_*" -type f -exec grep -l "O:[0-9]" {} \;

# Check for backdoors in web-accessible directories
find pub/media pub/static -type f \( -name "*.php" -o -name "*.phtml" \) -mtime -30

# Search for common webshell patterns
grep -r "eval\|base64_decode\|shell_exec\|system\|passthru" pub/media/ pub/static/ 2>/dev/null

# Check for suspicious recently modified files
find . -type f -mtime -7 -name "*.php" ! -path "./vendor/*" ! -path "./generated/*"
```
## 📚 References

- **Adobe Security Bulletin:** [APSB25-88](https://helpx.adobe.com/security/products/magento/apsb25-88.html)
- **CVE Details:** [CVE-2025-54236](https://nvd.nist.gov/vuln/detail/CVE-2025-54236)
- **Sansec Research:** [SessionReaper Analysis](https://sansec.io/research/sessionreaper)
- **Searchlight Cyber:** [Technical Deep Dive](https://slcyber.io/assetnote-security-research-center/why-nested-deserialization-is-still-harmful-magento-rce-cve-2025-54236)
- **MITRE ATT&CK:** T1190 (Exploit Public-Facing Application), T1505.003 (Web Shell)

## ⚖️ License

Use at your own risk


## 🆘 Support & Disclaimer

**IMPORTANT DISCLAIMERS:**

1. ⚠️ **This module provides INCOMPLETE protection** - It only blocks the frontend controller, not REST API or GraphQL
2. ⚠️ **This is NOT a substitute for patching** - Apply official Adobe patches immediately
3. ⚠️ **Use a WAF instead if possible** - WAF provides comprehensive protection across all attack vectors
4. ⚠️ **No warranty provided** - Use at your own risk
5. ⚠️ **Always test in staging first** - Verify compatibility with your store

### Priority Actions:

1. **Apply official Adobe patch** (APSB25-88)
2. **Implement WAF protection** (Cloudflare, AWS WAF, etc.)
3. **Add nginx/apache rules** for REST API protection
4. **Scan for compromise** using tools mentioned above
5. **Enable this module** only as temporary additional layer

**This module is a temporary band-aid, not a cure. Patch your system immediately!**
