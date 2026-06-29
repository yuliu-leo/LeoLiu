# Windows Hello Authentication Failure Analysis - ASIC Surface Laptop 7

**Date:** 26-30 June 2026  
**Affected Devices:** 5 x Surface Laptop 7  
**Status:** Analysis Complete - Remediation Pending

## 📋 Contents

- **Windows_Hello_Authentication_Analysis.md** - Comprehensive analysis report with root causes, troubleshooting steps, and remediation procedures
- **Windows_Hello_Dashboard.html** - Interactive HTML dashboard summarizing all findings (open in any browser)
- **checkpoint-001-analysis.md** - Initial analysis from previous session

## 🎯 Quick Summary

**Root Causes Identified:**
1. NGC credential store permission corruption
2. Account restriction status codes (AD-related)
3. System instability from unclean shutdown
4. RPC authentication policy hardening blocking credential provider
5. DISM initialization failures

**Priority Actions:**
- Fix NGC folder permissions (C:\windows\serviceProfiles\LocalService\AppData\Local\Microsoft\Ngc)
- Verify AD account status
- Temporarily disable strict RPC policies
- Apply Windows updates and repair DISM

## 📖 How to Use

1. **For stakeholder review:** Open Windows_Hello_Dashboard.html in a browser
2. **For detailed troubleshooting:** Read Windows_Hello_Authentication_Analysis.md
3. **For technical deep-dive:** Review both documents and TSS logs

## 🔗 Related Resources

- TSS Logs Location: C:\logs\TSS logs\TSS ASIC Windows Hello
- Event ID Reference: 7001 (NGC failure), 7060 (Face auth failure)
- Error Codes: 0xC000006D (STATUS_LOGON_FAILURE), 0xC0000380 (STATUS_ACCOUNT_RESTRICTION)

---
**Generated:** 30 June 2026
