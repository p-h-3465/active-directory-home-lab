 # Active Directory Home Lab

![Status](https://img.shields.io/badge/status-complete-brightgreen)
![Windows Server](https://img.shields.io/badge/Windows%20Server-2022-0078D4)
![Active Directory](https://img.shields.io/badge/Active%20Directory-Home%20Lab-003B5C)

## Project overview

This project documents the design and administration of a small business-style Microsoft Active Directory environment built in Oracle VirtualBox. The lab includes a Windows Server 2022 domain controller, two Windows 11 clients, centralized DNS, organizational units, users, security groups, Group Policy, permission-controlled file sharing, mapped drives, and a centrally deployed corporate wallpaper.

The environment was built to develop practical skills relevant to Tier 1 help desk, desktop support, and junior systems administration roles.

## Network architecture

```mermaid
flowchart TB
    Host["Windows host running VirtualBox"] --> NAT["AD-Lab-Net<br/>10.10.10.0/24"]
    NAT --> DC["LAB-DC01<br/>10.10.10.10"]
    NAT --> CL1["LAB-CL01<br/>10.10.10.21"]
    NAT --> CL2["LAB-CL02<br/>10.10.10.22"]
    DC --> Services["AD DS • DNS • GPO<br/>File and identity services"]
```

| System | Operating system | IP address | Purpose |
|---|---|---:|---|
| LAB-DC01 | Windows Server 2022 | 10.10.10.10 | Domain controller, DNS, Group Policy and file services |
| LAB-CL01 | Windows 11 Enterprise | 10.10.10.21 | Domain-joined client used by Alex Rivera |
| LAB-CL02 | Windows 11 Enterprise | 10.10.10.22 | Domain-joined client used by Jordan Lee |

**Domain:** `corp.haliotislab.test`  
**NetBIOS name:** `CORP`  
**Default gateway:** `10.10.10.1`  
**Client DNS server:** `10.10.10.10`

## Skills demonstrated

- Installed and configured Windows Server 2022 and Windows 11 virtual machines
- Configured static IPv4 addressing, gateways and DNS
- Installed Active Directory Domain Services and promoted a domain controller
- Configured DNS forwarders for external name resolution
- Joined two Windows 11 endpoints to an Active Directory domain
- Designed an OU structure for users, groups, workstations and servers
- Created and managed domain users and security groups
- Applied least-privilege access using share and NTFS permissions
- Mapped a network drive through Group Policy
- Verified policy application with `gpresult`
- Demonstrated access denied and access granted through group membership
- Performed a domain-user password reset and required password change
- Deployed a branded desktop wallpaper through Group Policy
- Diagnosed VirtualBox networking, DNS and GPO resource-path issues

## Implementation

### 1. Server and domain configuration

I installed Windows Server 2022, renamed the server `LAB-DC01`, assigned the static address `10.10.10.10/24`, installed AD DS and DNS, and created the `corp.haliotislab.test` forest.

![Static IP configuration](screenshots/04-domain-controller-static-ip.png)

![Domain controller promotion](screenshots/06-domain-controller-promoted.png)

![DNS forwarders](screenshots/07-dns-forwarders-configured.png)

### 2. Client deployment and domain membership

Two Windows 11 Enterprise clients were configured on the same VirtualBox NAT Network. Each client uses the domain controller as its DNS server and was joined to the domain.

![CL01 joined to domain](screenshots/08-cl01-joined-to-domain.png)

![CL02 joined to domain](screenshots/09-cl02-joined-to-domain.png)

![Domain client accounts](screenshots/10-domain-joined-client-computers.png)

### 3. Active Directory organization

I created a custom `HaliotisLab` OU structure with separate containers for users, groups, workstations and servers. Client computer accounts were moved into the Workstations OU, and domain users were placed in the custom Users OU.

![OU structure](screenshots/11-active-directory-ou-structure.png)

![Security group membership](screenshots/13-security-group-membership.png)

### 4. Secure file sharing

I created `C:\LabShare`, published it as `\\LAB-DC01\LabShare`, and used the `Lab-Share-Users` security group to manage access. Share and NTFS permissions were configured so approved users could read and modify files while administrators retained full control.

![Share permissions](screenshots/14-shared-folder-share-permissions.png)

![NTFS permissions](screenshots/15-shared-folder-ntfs-permissions.png)

### 5. Group Policy drive mapping

I created a user-based Group Policy Preference that maps `\\LAB-DC01\LabShare` as the `S:` drive. The GPO was linked to the appropriate OU and configured to reconnect at sign-in.

![Drive mapping GPO](screenshots/16-drive-map-group-policy.png)

![GPO linked to Users OU](screenshots/17-gpo-linked-to-users-ou.png)

The policy was validated on LAB-CL01 by creating a test file and confirming the applied GPO with `gpresult`.

![Mapped drive test](screenshots/18-mapped-drive-test-file-cl01.png)

![Applied policy result](screenshots/19-gpresult-drive-mapping-policy.png)

### 6. Group-based access control

Jordan Lee was initially left outside `Lab-Share-Users`, producing the expected access-denied result. After adding Jordan to the group and refreshing his sign-in token, access succeeded. Permissions were granted through group membership rather than directly to the user account.

| Before group membership | After group membership |
|---|---|
| ![Access denied](screenshots/20-cl02-access-denied-before-group-membership.png) | ![Access granted](screenshots/21-cl02-access-granted-after-group-membership.png) |

### 7. Account-support workflow

I reset Jordan's domain password in Active Directory and required a password change at the next sign-in.

![Password reset](screenshots/22-domain-user-password-reset.png)

### 8. Centralized desktop branding

I created a corporate-style wallpaper and configured a user GPO to deploy it from a controlled network path. The client desktop confirms centralized policy delivery.

![Wallpaper policy](screenshots/23-corporate-wallpaper-group-policy.png)

![Wallpaper deployed](screenshots/24-cl01-corporate-wallpaper-deployed.png)

## Troubleshooting performed

### VirtualBox network mismatch

The domain controller initially used the wrong VirtualBox network attachment. I corrected all VMs to use the same `AD-Lab-Net` NAT Network, restoring communication while retaining internet access.

### Client DNS configuration

One client initially used the virtual gateway as DNS. This prevented it from locating the domain controller. Setting its preferred DNS server to `10.10.10.10` restored domain-name resolution and allowed it to join the domain.

### External DNS resolution

The domain controller resolves internal domain records locally and forwards unresolved external queries to public DNS forwarders. This allows clients to use the domain controller for both Active Directory and internet name resolution.

### Wallpaper displayed as a black background

The wallpaper GPO applied, but the client could not retrieve the image from the original path. I verified the policy scope and security filtering, corrected the UNC path to a tested network location, refreshed Group Policy, and confirmed successful deployment.

## Results

- Functioning Windows Server 2022 domain controller
- Two domain-joined Windows 11 clients
- Working internal and external DNS resolution
- Organized users, groups, workstations and servers
- Group-controlled shared-folder access
- Automatic `S:` drive mapping through Group Policy
- Verified access changes after security-group membership updates
- Completed domain password-reset workflow
- Centrally deployed corporate desktop wallpaper

## Repository structure

```text
active-directory-home-lab/
├── README.md
└── screenshots/
    ├── 01-using-cmd-line-to-set-up-directories.png
    ├── 02-installing-windows-on-virtual-machine.png
    ├── ...
    └── 24-cl01-corporate-wallpaper-deployed.png
```

## Resume-ready summary

> Built and administered a Windows Server 2022 Active Directory home lab with two Windows 11 endpoints. Configured AD DS, DNS, organizational units, users, security groups, NTFS/share permissions, mapped drives, Group Policy, domain account-support workflows and centralized desktop deployment. Diagnosed and resolved VirtualBox networking, DNS and GPO resource-path issues.

## Future improvements

- Add DHCP services and reservations
- Deploy software through Group Policy
- Configure account-lockout and password policies
- Add Windows event-log monitoring
- Introduce a second domain controller for redundancy
- Integrate Microsoft Entra ID and cloud-management exercises

---

This environment is an independently built training lab using evaluation software and fictional organizational branding.
