# Active Directory Home Lab

A hands-on home lab where I built a small Windows domain from scratch, joined a client to it, and practiced the everyday tasks a help desk or junior sysadmin handles: password resets, account lockouts, group membership, account expiration, and shared folder permissions.

I'm CCNA certified and transitioning from retail into IT. I built this lab to learn how Active Directory works in practice and to document it as part of my portfolio.

## Table of Contents

1. [Lab Overview](#lab-overview)
2. [Phase 1: Virtual Machines](#phase-1-virtual-machines)
3. [Phase 2: Domain Controller Configuration](#phase-2-domain-controller-configuration)
4. [Phase 3: Organizational Units, Users and Groups](#phase-3-organizational-units-users-and-groups)
5. [Joining the Windows 11 Client to the Domain](#joining-the-windows-11-client-to-the-domain)
6. [Phase 4: Help Desk Scenarios](#phase-4-help-desk-scenarios)
7. [File Shares and Permissions](#file-shares-and-permissions)
8. [Group Policy](#group-policy)
9. [Troubleshooting and Lessons Learned](#troubleshooting-and-lessons-learned)
10. [Skills Demonstrated](#skills-demonstrated)
11. [Future Improvements](#future-improvements)

## Lab Overview

| Component | Details |
|---|---|
| Host hardware | HP ENVY x360 (Intel Core i7-1065G7, upgraded from 12 GB to 16 GB DDR4-3200 Dual Channel, 512 GB SSD) |
| Hypervisor | VMware Workstation Pro (migrated from VirtualBox, see [Troubleshooting](#troubleshooting-and-lessons-learned)) |
| Domain controller | Windows Server 2022, hostname `DC01` (2 vCPUs, 2.5 GB RAM) |
| Domain | `LAB.LOCAL` |
| Lab network | VMware `vmnet1` (host-only), `192.168.71.0/24`, mask `255.255.255.0` |
| Domain controller IP | `192.168.71.10` (static, outside the DHCP range) |
| DHCP range | `192.168.71.128` to `192.168.71.254` (VMware's built-in DHCP service) |
| Client | Windows 11 Pro (2 vCPUs, 4 GB RAM), joined to `LAB.LOCAL` |
| Admin tools | Active Directory Users and Computers, Active Directory Administrative Center |

**What the lab includes:**

- Windows Server 2022 promoted to a domain controller with Active Directory Domain Services
- A Windows 11 Pro client joined to the domain
- Custom OUs for user accounts and groups
- Domain users who must change their password at first logon
- Common help desk tasks performed and tested from the client side
- File shares (HR and Finance) with group-based NTFS permissions
- Group Policy for password and lockout rules, automatic drive mapping, and Control Panel restrictions

![Domain controller VM](screenshots/TortugaVerde.png)
*Windows Server 2022 VM (DC01) running in VMware Workstation.*

![Windows 11 client VM](screenshots/VM_Windows.png)
*Win11-Client1 and WS2022-DC in the VMware Workstation library.*

## Phase 1: Virtual Machines

1. Created a VM, assigned hardware, and installed **Windows 11 Pro**.
   - Created a local user and completed the basic setup.
2. Created a second VM, assigned hardware, and installed **Windows Server 2022**.
   - Installed the Active Directory Domain Services role.

![Active Directory installed](screenshots/ADinstalled.png)
*Active Directory Administrative Center after the installation.*

## Phase 2: Domain Controller Configuration

1. Renamed the server to **DC01**.
2. Added a second network adapter so the server has two interfaces:
   - **Adapter 1: Host-only.** Keeps the internal lab network isolated from my home network.
   - **Adapter 2: NAT.** Gives the VM access to the home internet connection.
3. Assigned a **static IP address** to the lab-facing Ethernet adapter, outside of the DHCP server range:
   - IP address: `192.168.71.10`
   - Subnet mask: `255.255.255.0`
   - This address sits below the DHCP range (`192.168.71.128` to `192.168.71.254`), so it can never be handed out to another machine.

![VMware DHCP settings](screenshots/WS2022DHCP_Range.png)
*DHCP settings for the `vmnet1` lab network in VMware's Virtual Network Editor (30-minute default lease, 2-hour max lease).*

4. Installed Active Directory Domain Services.
5. Promoted the server to a **domain controller** and created the new forest/domain `LAB.LOCAL`.

> **Why static IP?** A domain controller also provides DNS for the domain. Clients must always be able to find it at the same address, so it can't change through DHCP.

<!-- TODO: add a simple topology diagram (draw.io) showing DC01, the client, and the host-only and NAT adapters. -->

## Phase 3: Organizational Units, Users and Groups

I created two Organizational Units (OUs) to keep the directory organized:

| OU | Purpose |
|---|---|
| `Accounts` | Contains user accounts only |
| `Groups` | Contains security groups only |
| `Workstations` | Contains workstation computer accounts (the default `Computers` container can't be linked to a GPO) |

**Creating a user:**

1. Right-click the `Accounts` OU, then New, then User.
2. Enter first name, last name, and user logon name.
3. Set an initial password and leave **"User must change password at next logon"** checked.

![Creating the first user](screenshots/FirstUser.png)
*New user object created in `LAB.LOCAL/Accounts`.*

## Joining the Windows 11 Client to the Domain

1. On the Windows 11 VM, set the Ethernet adapter's **DNS server to the domain controller** (`192.168.71.10`). Without this the client can't locate the domain.
2. Go to **Settings, System, About, Domain or workgroup** and join `LAB.LOCAL`.
3. Authenticate with a domain account that has permission to join machines.
4. Restart. The computer now appears in Active Directory.

![Welcome to the LAB.LOCAL domain](screenshots/firtsMachineLabLocal.png)
*Successful domain join.*

After joining, domain users can sign in from the Windows 11 machine. New users are prompted to change their password at first logon:

![First login with password change prompt](screenshots/UserFirstLogin.png)
*Domain user signing in from the client.*

## Phase 4: Help Desk Scenarios

These are the scenarios I practiced, with the steps I followed and how I verified each one.

### 1. User forgot their password

1. On DC01, open **Active Directory Users and Computers**.
2. Use **Find** to search the directory (or the `Accounts` OU) by first and last name.
3. Right-click the user, choose **Reset Password**.
4. Enter a temporary password and make sure **"User must change password at next logon"** is checked.
5. Tell the user to log off and on again.

**Verification:** On the Windows 11 client, the user signed in with the temporary password and was prompted to set a new one.

![Reset password dialog](screenshots/ResetPassword.png)
*Resetting a user's password in AD Users and Computers.*

![Client prompts for a new password](screenshots/ResetPassword1.png)
*The client asks the user to choose a new password at sign-in.*

### 2. Account is locked out

1. Find the user in Active Directory.
2. Open **Properties, Account** tab.
3. Check **Unlock account** and apply.
4. Ask the user whether they remember their password. If not, reset it (see scenario 1).

![Unlock account](screenshots/UnlockAccount.png)
*The Unlock account option on the Account tab.*

### 3. Disable or enable an account

Used when someone is on extended vacation or leave and should not have access to the company network.

1. Find the user.
2. Open **Properties, Account**.
3. Under Account options, check **Account is disabled** to disable, or uncheck it to enable.

![Disabled account](screenshots/EnableDisableAccount.png)
*An account with "Account is disabled" checked.*

### 4. Account expiration (contractors and temporary staff)

Active Directory can expire an account automatically on a set date, which is useful for contractors.

1. Find the user.
2. Open **Properties, Account**.
3. Under **Account expires**, choose **End of** and select a date.

![Account expiration](screenshots/AccountExpiration.png)
*Account set to expire on January 10, 2027.*

> **Security note:** If a user calls asking to have their account re-enabled and it has an expiration date set, do **not** extend or enable it on the user's request alone. Only do so when a manager or HR requests it.

### 5. Add a user to a group

1. Find the user.
2. Open **Properties, Member Of**.
3. Click **Add**, type the group name, then **Apply**.

![Member Of tab](screenshots/AddToaGroup.png)
*User added to the `HR` security group (in addition to Domain Users).*

## File Shares and Permissions

Because this is a virtual lab, I created shared folders on the Windows Server instead of setting up a separate file server.

**Folder structure** (in `Documents` on the server):

```
Shares/
├── Finance/
│   └── Payslips/
└── HR/
    ├── HR_Forms/
    └── Resumes/
```

**Configuration (HR share):**

1. Right-click `HR`, then Properties, Sharing, Advanced Sharing.
2. Check **Share this folder**, click **Permissions**, and give **Everyone: Full Control** at the share level. Access is then controlled with NTFS permissions.
3. On the **Security** tab, click Add and enter the `HR` group.
4. Grant **Modify** (not Full Control). Full Control is reserved for administrators.

Result: members of the `HR` group can create, modify, and delete files and folders under `HR`, and users outside the group are not granted access.

The `Finance` share follows the same pattern, using the `Finance` security group.

![HR folder NTFS permissions](screenshots/PermissionsHR.png)
*`LAB\HR` group with Modify permission on the HR folder.*

**Mapping the share manually on the client:**

1. On the Windows 11 client, open File Explorer, right-click **Network**, and choose **Map network drive**.
2. Enter the path to the share (`\\LAB.LOCAL\HR`), or browse for it.
3. Choose a drive letter and finish.

![Map network drive](screenshots/MapPermissions.png)
*Browsing to the `hr` share under `LAB.LOCAL`.*

![Mapped HR drive](screenshots/HR_Folders.png)
*The share mapped as drive `H:` showing the `HR_Forms` and `Resumes` folders.*

Mapping drives by hand doesn't scale, so I automated it with Group Policy (next section).

## Group Policy

Group Policy lets me configure settings once on the domain controller and apply them to every user or computer in the domain. A **Group Policy Object (GPO)** does nothing until it is **linked** to the domain or an OU, and it then applies to everything inside that location.

| GPO | Linked to | Purpose |
|---|---|---|
| Default Domain Policy | `LAB.LOCAL` (domain) | Password policy and account lockout policy |
| `USR - Map HR Drive` | `Accounts` OU | Maps `H:` for members of the `HR` group |
| `USR - Map Finance Drive` | `Accounts` OU | Maps `F:` for members of the `Finance` group |
| `USR - Restrict Control Panel` | `Accounts` OU | Blocks access to Control Panel and Settings |

> **Why the domain level for passwords?** Password and lockout policies for domain accounts only take effect when they are set at the domain level, so I edited the Default Domain Policy for these. For user-targeted settings (drive maps, restrictions) I linked separate GPOs to the `Accounts` OU. In a production environment I would keep the Default Domain Policy mostly untouched and use fine-grained password policies.

### 1. Password policy

Path: `Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies > Password Policy`

| Setting | Value |
|---|---|
| Enforce password history | 24 passwords remembered |
| Maximum password age | 90 days |
| Minimum password age | 1 day |
| Minimum password length | 10 characters |
| Password must meet complexity requirements | Enabled |
| Store passwords using reversible encryption | Disabled |

![Password policy](screenshots/GPO-Password.png)
*Password policy configured in the Default Domain Policy.*

### 2. Account lockout policy

Path: `Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies > Account Lockout Policy`

| Setting | Value |
|---|---|
| Account lockout threshold | 5 invalid logon attempts |
| Account lockout duration | 30 minutes |
| Reset account lockout counter after | 30 minutes |

![Account lockout policy](screenshots/GPO-Account_lock.png)
*Account lockout policy in the Default Domain Policy.*

**Test:** From the Windows 11 client, I entered a wrong password repeatedly for a test user. After 5 failed attempts the account was locked out, and Windows showed the lockout message:

![Locked out user](screenshots/GPO-User_locked.png)
*The account is locked out after exceeding the threshold.*

I then resolved it using the unlock steps from [Help Desk Scenario 2](#2-account-is-locked-out).

### 3. Automatic drive mapping with item-level targeting

Instead of mapping network drives by hand, I used Group Policy Preferences.

1. Right-click the `Accounts` OU and choose **Create a GPO in this domain, and Link it here**.
2. Name it `USR - Map HR Drive` (and later `USR - Map Finance Drive`).
3. Edit the GPO and go to `User Configuration > Preferences > Windows Settings > Drive Maps`.
4. Create a new **Mapped Drive** with action **Create**, the path to the share, **Reconnect** enabled, and the drive letter (`H:` for HR, `F:` for Finance).
5. On the **Common** tab, enable **Item-level targeting** and target the matching **Security Group** (`LAB\HR` or `LAB\Finance`).

Both GPOs are linked to the same OU, but item-level targeting means each user only receives the drive for the group they belong to.

![GPOs linked to the Accounts OU](screenshots/GPO-MapFinance.png)
*The drive mapping GPOs linked to the `Accounts` OU in Group Policy Management.*

**Test:** Signing in as a user in the `Finance` group mapped the `F:` drive automatically, with no manual steps.

![Finance drive mapped automatically](screenshots/GPO-USR-finance.png)
*The Finance share mapped as `F:` by Group Policy, showing the `Payslips` folder.*

### 4. Restrict Control Panel

I created `USR - Restrict Control Panel`, linked to the `Accounts` OU, and enabled **Prohibit access to Control Panel and PC settings** under `User Configuration > Policies > Administrative Templates > Control Panel`. Administrator accounts live outside the `Accounts` OU so they are not affected.

### Verifying with `gpresult`

On the client I forced a refresh and checked which policies actually applied to the signed-in user:

```
gpupdate /force
gpresult /r
```

![gpresult output](screenshots/GPO-USR_Restrict_CP.png)
*`gpresult /r` shows the user in `OU=Accounts` with all three user GPOs applied, and the user's security group memberships (including `Finance`).*

All three GPOs show as applied because they are linked to the user's OU. The drive-map GPOs then use item-level targeting to decide which drive each user receives.

## Troubleshooting and Lessons Learned

Running two Windows VMs simultaneously on a thin-and-light laptop surfaced several real-world hardware, hypervisor, and OS deployment bottlenecks before I could even reach Active Directory:

### 1. VirtualBox Performance Throttling vs. Windows Security (VBS/Hyper-V)
I originally built the lab in VirtualBox, but severe CPU throttling made Windows Server 2022 nearly unusable (indicated by VirtualBox's green turtle icon). Windows Security features on my host machine—specifically **Core Isolation / Memory Integrity** and Virtualization-Based Security (VBS)—prevented VirtualBox from accessing hardware virtualization (`VT-x`) directly. Rather than permanently lowering host security or fighting firmware-level VBS locks, I migrated the lab to **VMware Workstation Pro**, which runs natively alongside Windows Hyper-V/VBS at full speed.

![Core isolation settings](screenshots/CoreIsolatio.png)
*Windows Security, Core isolation settings I was working with while troubleshooting.*

### 2. Thermal Maintenance and RAM Upgrade Diagnostics
Running both VMs on my laptop's factory **12 GB RAM** (8 GB Micron + 4 GB SK Hynix) pushed memory utilization to 100%, forcing heavy SSD paging and thermal fan throttling.
- **Thermal servicing:** Opened the chassis, cleaned dust buildup from the cooling fans, and replaced dried factory thermal paste on the CPU.
- **Memory isolation & POST diagnostics:** Attempted to upgrade to 24 GB using an aftermarket 16 GB module (`Corsair Vengeance DDR4-3200`), which resulted in a black screen and a blinking **Caps Lock** POST error code. I isolated the issue by testing each SODIMM slot individually with the known-good 8 GB Micron stick, confirming both motherboard slots were healthy and identifying a sub-timing/JEDEC incompatibility with the aftermarket module on HP's locked BIOS.
- **Final resolution:** Paired two matched **8 GB Micron DDR4-3200** modules for **16 GB in symmetric Dual Channel**, and tuned VM allocations (2.5 GB for `DC01` and 4 GB for `Win11-Client1`) so total host usage stays around 13–14 GB with zero disk paging.

### 3. VMware "Easy Install" & Windows 11 Deployment Bypasses
- **License terms error on Windows Server 2022:** Using VMware's *Easy Install* wizard injected an unattended answer file that failed with *"Windows cannot find the Microsoft Software License Terms"*. Creating the VM with *"I will install the operating system later"* and mounting the ISO manually resolved the issue.
- **TPM & OOBE requirements on Windows 11 Pro:** To deploy the client VM cleanly with a local administrator account (avoiding Microsoft cloud account prompts) and without virtual TPM blockers, I used the installer command prompt (`Shift + F10`) to set `BypassTPMCheck` and `BypassSecureBootCheck` under `HKLM\SYSTEM\Setup\LabConfig` and `oobe\bypassnro` during initial setup.

**VirtualBox vs. Windows Security.** I originally built the lab in VirtualBox, but ran into conflicts with Windows Security features on my host machine (Core isolation / Memory integrity, which use virtualization-based security). Rather than lowering the security settings on my host, I migrated the lab to **VMware Workstation**, which worked well alongside them.

![Core isolation settings](screenshots/CoreIsolatio.png)
*Windows Security, Core isolation settings I was working with while troubleshooting.*

### 4. I can't find teh coputer OU
- When I wanted to apply GPOs to the Windows 11 client, I couldn't find an OU called `Computers`. It turns out `Computers` is a default **container**, not an OU, so it doesn't appear in Group Policy Management and GPOs can't be linked to it. I created a `Workstations` OU and moved the client computer there.

**Other lessons:**

- The client's DNS must point to the domain controller or the domain join will fail.
- Keeping the lab network host-only protects my home network while NAT still provides updates.
- Never enable an expired account without a manager or HR request.
- Give groups Modify, not Full Control, on shared folders.
- Group Policy changes need `gpupdate /force`, and user settings need a log off and back on. Use `gpresult /r` to confirm what applied.
- Item-level targeting lets one GPO serve several groups without creating a separate OU for each.

## Skills Demonstrated

- Installing and configuring Windows Server 2022
- Active Directory Domain Services and DNS fundamentals
- Promoting a domain controller and joining clients to a domain
- User, group, and OU management
- Common help desk tasks: password resets, unlocks, enable/disable, expiration
- File sharing with share and NTFS permissions (least privilege)
- Group Policy: password and lockout policy, drive mapping with item-level targeting, user restrictions
- Verifying and troubleshooting policy with `gpupdate` and `gpresult`
- Virtual networking: host-only vs. NAT, static addressing
- Troubleshooting virtualization issues
- Technical documentation

## Future Improvements

- [x] Configure Group Policy (password policy, drive mapping, restrictions)
- [x] Add a Finance group and share with separate permissions
- [x] Practice account lockout policy testing
- [ ] Add a network topology diagram
- [ ] Automate user creation with PowerShell and a CSV file
- [ ] Move DHCP from VMware's built-in service to a DHCP role on the domain controller (and disable the VMware DHCP on `vmnet1` to avoid conflicts)
- [ ] Add computer-level GPOs for the `Workstations` OU (firewall, Windows Update, desktop background)

## Notes

This is a lab environment using fictional users. No real credentials or personal data are included in this repository.
