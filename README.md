# Windows Server Enterprise Infrastructure Project

## 📌 Project Overview

Built a multi-server Windows environment for **centralized identity, name resolution, address assignment, policy management, virtualization, update management, and storage services**.

🚀 **Key Highlights:**

- Promoted a **Server Core domain controller** with PowerShell to create the `ethan.local` domain
- Configured **DHCP** (scopes, superscope, multicast scope, reservation, options) and a **DNS forwarder**
- Set up **Hyper-V Replica** between hosts and installed and configured **WSUS**
- Created **Storage Spaces** and connected a second server over **iSCSI**

---

## 🔧 What I Built

- Deployed Windows Server virtual machines, including a Server Core domain controller and two Desktop Experience member servers.
- Configured static IP and DNS settings before domain promotion.
- Installed Active Directory Domain Services with PowerShell and promoted the Server Core machine to create the `ethan.local` domain.
- Configured the default domain password policy to require password changes every 30 days.
- Joined member servers to the Active Directory domain.
- Installed and authorized DHCP in Active Directory.
- Created DHCP scopes, a superscope, a multicast scope, a client reservation, and DHCP options for gateway, DNS servers, and DNS domain name.
- Configured a DNS forwarder to 8.8.8.8.
- Created a Storage Spaces storage pool and virtual disk.
- Configured an iSCSI target and connected a second server as the iSCSI initiator.
- Installed Hyper-V, created and started a virtual machine, and configured Hyper-V Replica between hosts.
- Installed WSUS, completed post-installation configuration, and configured Microsoft Update as the upstream synchronization source.

---

## 🛠 Tools Used

✔ **Windows Server** - Server Core and Desktop Experience  
✔ **Active Directory Domain Services** - Domain and identity  
✔ **DNS** - Name resolution and forwarding  
✔ **DHCP** - Address assignment  
✔ **Group Policy** - Domain password policy  
✔ **Hyper-V & Hyper-V Replica** - Virtualization and replication  
✔ **WSUS** - Update management  
✔ **Storage Spaces & iSCSI** - Storage services  
✔ **PowerShell** - Installation and configuration

---

## 📸 Screenshot Evidence

> 💾 **[Download Screenshots PDF](Docs/windows-server-enterprise-infrastructure-project-screenshots.pdf)**

The PDF shows server deployment, domain promotion, password-policy verification, DHCP configuration, DNS forwarding, storage configuration, iSCSI connection, Hyper-V and replica setup, and WSUS configuration.

---

## ✅ Skills Demonstrated

✅ Windows Server administration  
✅ Active Directory deployment  
✅ DNS and DHCP configuration  
✅ Group Policy password-policy management  
✅ Domain join and server verification  
✅ Hyper-V virtualization and replication  
✅ WSUS update management  
✅ Storage Spaces and iSCSI configuration  
✅ Systems troubleshooting and documentation
