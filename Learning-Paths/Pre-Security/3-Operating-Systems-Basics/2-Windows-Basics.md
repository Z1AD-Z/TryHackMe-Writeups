# Windows Basics

Learner notes from my TryHackMe journey covering the Windows workspace, File Explorer, system configuration, Task Manager, and built-in security tools.

## Task 1: Introduction

* **Scenario:** New employee onboarding on a Windows Server 2019 workstation (`TryHatMe`) to practice navigating the Windows GUI, organizing files, managing applications, checking system resources, and verifying security settings.
* **Key Focus Areas:**
  * Desktop, Taskbar, and Start menu navigation
  * File Explorer and directory paths
  * Windows Settings, Control Panel, and Task Manager
  * Windows Security and Windows Defender Firewall

## Task 2: Exploring the Windows Workspace

* **Accounts & Authentication:**
  * **Guest:** Restricted temporary access with minimal permissions and no system setting changes.
  * **Standard:** Everyday user account for running apps and changing personal settings without system-wide changes.
  * **Administrator:** Full privileged control over software installation, configuration, and user management.
* **Workspace & Built-in Tools:**
  * Explored the Desktop, Taskbar, Start menu, Search, Task View, Notepad, and File Explorer on Windows Server 2019.
  * Checked system hardware and OS details in **About your PC** (`Settings > System > About`).
  * Navigated to `C:\Users\Administrator\Desktop\TryHatMe Onboarding` in File Explorer and opened `Welcome.txt` in Notepad.

<p align="center">
  <img src="screenshots/p2.png" alt="Windows Settings About Page Showing Device and Windows Specifications" width="700"/>
</p>

<p align="center">
  <img src="screenshots/p1.png" alt="File Explorer in TryHatMe Onboarding and Welcome.txt in Notepad" width="700"/>
</p>

## Task 3: Configuring and Securing Windows

* **Managing Applications & Updates:**
  * **Windows Update:** Keeps the OS, native apps, and security features patched via Settings.
  * **Installing & Uninstalling Apps:** Compared Microsoft Store vs. `.exe`/`.msi` installers, ran the `TryHatMeWelcome` installer from `TryHatMe Onboarding`, and reviewed uninstall methods (Microsoft Store, **Add or remove programs** in Settings, **Uninstall a program** in Control Panel, or built-in uninstallers).

<p align="center">
  <img src="screenshots/p3.png" alt="Running TryHatMeWelcome Installer and Revealing the Welcome Flag" width="700"/>
</p>

* **System Configuration & Monitoring:**
  * **Windows Settings vs. Control Panel:** Explored system configuration tools, including regional settings (`Settings > Time & Language > Region`), alongside the legacy Control Panel interface.
  * **Task Manager:** Monitored real-time activity across its five tabs (**Processes**, **Performance**, **Users**, **Details** with PIDs, and **Services**).

<p align="center">
  <img src="screenshots/p4.png" alt="Windows Settings Time and Language Region Configuration" width="700"/>
</p>

<p align="center">
  <img src="screenshots/p5.png" alt="Task Manager Users Tab Showing Active Administrator Session" width="700"/>
</p>

* **Native Windows Security:**
  * **Windows Security Dashboard:** Reviewed **Virus & threat protection**, **Firewall & network protection**, **App & browser control**, and **Device security**.
  * **Custom Malware Scan:** Opened **Virus & threat protection > Scan options**, selected **Custom scan**, and scanned `C:\Users\Administrator\Desktop\TryHatMe Onboarding`, detecting the safe `Virus:DOS/EICAR_Test_File` in `tryhatmemaldoc.txt`.
  * **Windows Defender Firewall:** Reviewed network profiles (**Domain**, **Private**, **Public**) and **Advanced settings** (inbound/outbound rules, rule details, and filtering).

<p align="center">
  <img src="screenshots/p6.png" alt="Windows Security Virus and Threat Protection Scan Options" width="700"/>
</p>

<p align="center">
  <img src="screenshots/p7.png" alt="Selecting Custom Scan in Windows Security" width="700"/>
</p>

<p align="center">
  <img src="screenshots/p8.png" alt="Custom Scan Detection Details for EICAR Test File" width="700"/>
</p>

## Lab & Investigation Notes

* **Workstation:** `TryHatMe` — Windows Server 2019 Datacenter (Version `1809`, `64-bit`, `AMD EPYC 7571 2.20 GHz`, `4.00 GB` RAM)
* **Onboarding Folder Path:** `C:\Users\Administrator\Desktop\TryHatMe Onboarding`
* **Welcome File Flag (`Welcome.txt`):** `THM{welcome_to_tryhatme!}`
* **Installer Flag (`TryHatMeWelcome`):** `THM{your_first_day!}`
* **Custom Scan Detection:** `Virus:DOS/EICAR_Test_File` (`C:\Users\Administrator\Desktop\TryHatMe Onboarding\NewHireDocs\tryhatmemaldoc.txt`)