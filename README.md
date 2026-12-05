# Active Directory & Group Policy: Blocking USB Removable Storage

## 📌 Project Overview
This home lab demonstrates how to enforce endpoint data-loss prevention (DLP) by blocking USB removable storage devices across domain-joined **Windows 10** workstations using **Computer Configuration Group Policy** on **Windows Server 2022 (`DC01`)**.

### 🛠️ Lab Environment & Technologies
* **Virtualization:** VMware Workstation
* **Domain Controller:** Windows Server 2022 (`DC01.corp.local`)
* **Client Workstation:** Windows 10 Pro x64 (Domain-joined to `corp.local`)
* **Roles & Tools:** Active Directory Domain Services (AD DS), Group Policy Management Console (`gpmc.msc`), Windows Registry (`regedit`), PowerShell

---

## ⚙️ Step 1: Configuring the Removable Storage GPO on `DC01`
1. Opened **Group Policy Management (`gpmc.msc`)**, created a new GPO named **`GPO-Block-USB-Storage`**, and linked it to the **`corp.local`** domain root so all domain-joined computer objects receive the policy.
2. Edited **Computer Configuration > Policies > Administrative Templates > System > Removable Storage Access** and set the following policies to **Enabled**:
   * **Removable Disks: Deny execute access**
   * **Removable Disks: Deny read access**
   * **Removable Disks: Deny write access**

![GPO Removable Storage Access Settings](01-gpo-usb-block-settings.png)

---

## ✅ Step 2: Client-Side Registry Enforcement Verification (Windows 10)
1. Forced a Group Policy update on the Windows 10 workstation (`gpupdate /force`).
2. Verified direct OS policy enforcement in **Registry Editor (`regedit`)** under `HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows\RemovableStorageDevices\{53f5630d-b6bf-11d0-94f2-00a0c91efb8b}`, confirming **`Deny_Execute`**, **`Deny_Read`**, and **`Deny_Write`** are all enforced at **`0x00000001 (1)`**.

![Windows 10 Registry Policy Enforcement](03-windows10-registry-enforcement.png)

---

## 🐛 Key Takeaways
* **Computer Scope vs. User OU Scope:** Because `Removable Storage Access` is configured under **Computer Configuration**, the GPO must be linked to the domain root (`corp.local`) or an Organizational Unit containing **Computer objects**—linking it solely to a User OU (such as `OU=HR Department`) will not apply to client machines.
* **Registry Verification:** Validating policy GUIDs under `HKLM\SOFTWARE\Policies\...` provides definitive proof of GPO enforcement even in virtualized environments without physical USB hardware attached.
