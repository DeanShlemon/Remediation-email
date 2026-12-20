**Subject:** Vulnerability Remediation Commands & Scripts for Testing and Deployment

**Hi Jimmy and Team,**

Based on our initial vulnerability scan and assessment, we have prepared remediation commands and scripts to assist with the remediation efforts. These can be integrated into your deployment platform (e.g., SCCM). Please review and test them before deploying to production.

All commands below should be run as **Administrator**.

---

### 1. Windows OS Updates (Re-enable Automatic Updates)

Run the following commands in **Command Prompt (Admin)**:

```shell
reg add "HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU" /v ScheduledInstallDay /t REG_DWORD /d 0 /f
reg add "HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU" /v NoAutoUpdate /t REG_DWORD /d 0 /f
reg add "HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU" /v AUOptions /t REG_DWORD /d 4 /f
```

Then open **Settings > Windows Update** and install all pending updates until none remain.

Verify the configuration with:

```shell
reg query "HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU"
```

---

### 2. Guest Account Group Membership (Remove from Administrators & Disable)

Run the following commands in **Command Prompt (Admin)**:

```shell
net localgroup Administrators Guest /delete
net user Guest /active:no
```

Verify the changes with:

```shell
net localgroup Administrators
net user Guest
```

The Guest account should no longer be a member of the local Administrators group, and its account status should be inactive.

---

### 3. Third-Party Software Removal (Outdated Wireshark & WinPcap)

The following PowerShell script is available to assist with the removal of Wireshark and WinPcap.

[View Wireshark and WinPcap Removal Script](https://github.com/kenbananola/ken-remediation-scripts/blob/main/wireshark-winpcap-force-remove.ps1)

Please review the script, verify its integrity and test it in a controlled environment before running it with administrative privileges.

Once completed, verify that Wireshark and WinPcap have been successfully uninstalled.

---

### 4. SMB Signing (Require SMB Signing)

Run the following command in **PowerShell (Admin)**:

```powershell
Set-SmbServerConfiguration -RequireSecuritySignature $true -EnableSecuritySignature $true -Force
```

Verify the configuration with:

```powershell
Get-SmbServerConfiguration | Select-Object RequireSecuritySignature, EnableSecuritySignature
```

Both values should return **True**.

---

### 5. RDP Network Level Authentication (Re-enable NLA)

Run the following command in **PowerShell (Admin)**:

```powershell
Set-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp" -Name "UserAuthentication" -Value 1 -Force
```

Verify the configuration with:

```powershell
Get-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp" -Name "UserAuthentication"
```

`UserAuthentication` should return **1**.

---

### 6. Weak LAN Manager Authentication Level (Enforce NTLMv2)

Run the following command in **Command Prompt (Admin)**:

```shell
reg add "HKLM\SYSTEM\CurrentControlSet\Control\Lsa" /v LmCompatibilityLevel /t REG_DWORD /d 5 /f
```

Verify the configuration with:

```shell
reg query "HKLM\SYSTEM\CurrentControlSet\Control\Lsa" /v LmCompatibilityLevel
```

`LmCompatibilityLevel` should return **0x5**.

---

Please ensure that all proposed changes are tested for compatibility and approved through the appropriate change management process before production deployment.

Once remediation is complete, please let me know so we can conduct follow-up vulnerability scans to verify the results.

Let me know if you have any questions or need any adjustments!

Best regards,  
**Dean Shlemon, Security Analyst**<br/>
**Governance, Risk, and Compliance**
