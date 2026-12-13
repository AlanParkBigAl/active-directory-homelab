## Domain Controller Setup

- Installed Windows Server 2022 (Desktop Experience) in VMware
- Renamed the server to `BR-QL-01`
- Set a static IP (`10.1.10.1/24`) with loopback DNS (`127.0.0.1`)
- Installed the Active Directory Domain Services (AD DS) role
- Promoted `BR-QL-01` to a Domain Controller in a new forest (`alanpark.com`)
- Verified domain health via PowerShell (`Get-ADDomain`), `whoami`, `systeminfo`, and ADUC

---

### Configuration Process (Step-by-Step)

<details>
<summary><strong>Click to expand configuration walkthrough screenshots</strong></summary>

#### Step 1: Configure Static IPv4 & Loopback DNS
Assigned static IP `10.1.10.1` (`255.255.255.0`) on `Ethernet0` and pointed Preferred DNS to `127.0.0.1` ahead of AD DS promotion.
Set a static IP first so clients can always find the domain controller and its DNS.
![Static IP Configuration](./images/step-01-static-ip.png)

#### Step 2: Install Active Directory Domain Services (AD DS) Role
Added the **Active Directory Domain Services** role via Server Manager's *Add Roles and Features Wizard*.
![Install AD DS Role](./images/step-02-install-adds.png)

#### Step 3: Promote Server to Domain Controller (New Forest)
Configured `BR-QL-01` as the primary Domain Controller for the new root domain `alanpark.com`.
![Promote to Domain Controller](./images/step-03-dc-promotion.png)

</details>

---

### Verification Results

#### 1. Server Manager — Local Server (`BR-QL-01`)
![Server Manager Local Server](./images/01-server-manager.png)

#### 2. PowerShell Domain Verification (`Get-ADDomain`)
![PowerShell Get-ADDomain](./images/02-powershell-domain.png)

#### 3. Active Directory Users and Computers (`alanpark.com`)
![Active Directory Users and Computers](./images/03-aduc.png)

#### 4. Command Prompt Verification (`whoami` & `systeminfo`)
![Command Prompt Verification](./images/04-cmd-verification.png)
