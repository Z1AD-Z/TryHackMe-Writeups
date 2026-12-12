# Virtualisation Basics

Beginner notes from my TryHackMe journey on virtualization, hypervisors, containers, and managing VMs.

## What I Practiced

- **Why Virtualization Matters:** Moves past "one server = one application" to cut costs, raise hardware utilization, speed up deployment, and scale more easily.
- **Hypervisors, VMs & Containers:**
  - **Hypervisor:** Creates and manages VMs (**Type 1** runs directly on hardware; **Type 2** runs inside an existing OS, like VirtualBox or VMware Workstation).
  - **Lab Machine (VM):** Full virtual computer with its own OS and isolated resources.
  - **Container:** Lightweight, isolated environment sharing the host OS kernel (commonly run with Docker) for fast startup and low overhead.
- **Managing VMs (AutoGalo Lab):**
  - Restarted `Mail-SERVER` from an **Error** state back to **Running**.
  - Created `Marketing-VM` (`4` CPU cores, `8` GB memory, `100` GB disk).
  - Checked host usage across `HV-PROD-01`, `HV-PROD-02`, and `HV-BACKUP-01`[cite: 36, 37, 38, 39, 40].

### VM States & Restarting `Mail-SERVER`

<p align="center">
  <img src="screenshots/pc2.png" alt="Virtual Machines List After Fixing Mail-SERVER" width="700"/>
</p>[cite: 38]

### Creating `Marketing-VM`

<p align="center">
  <img src="screenshots/pc3.png" alt="Create Virtual Machine Modal Initial View" width="700"/>
</p>[cite: 37]

<p align="center">
  <img src="screenshots/pc4.png" alt="Create Virtual Machine Form Filled for Marketing-VM" width="700"/>
</p>[cite: 36]

<p align="center">
  <img src="screenshots/pc6.png" alt="Marketing-VM Running at Top of Virtual Machines List" width="700"/>
</p>[cite: 39]

### Host Hardware Usage

<p align="center">
  <img src="screenshots/pc5.png" alt="Host Monitoring for HV-PROD-01, HV-PROD-02, and HV-BACKUP-01" width="700"/>
</p>[cite: 40]

## Quick Checks

- **Shared by multiple applications via virtualization:** Physical server hardware/resources.
- **Software managing resources for each lab machine:** Hypervisor.
- **Hypervisor type for a personal study lab:** Type 2.
- **Best fit for running multiple small apps on one lab machine:** Containers.
- **Longest-running VM:** `Monitoring-SYS` (`3 weeks, 2 days`).
- **VM using the most memory:** `DB-Cluster-01` (`32 GB`).
- **Running VMs after fixing `Mail-SERVER`:** `8` (`WebServer-PROD`, `DB-Cluster-01`, `Backup-SERVER`, `Monitoring-SYS`, `Mail-SERVER`, `FileServer-01`, `File-Server-2`, `File-Server-3`).
- **Physical host running the most VMs:** `HV-PROD-02` (`8` VMs)[cite: 36, 37, 38, 39, 40].