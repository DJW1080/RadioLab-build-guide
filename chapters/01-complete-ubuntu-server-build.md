# Chapter 1: From Windows to Your First Ubuntu Server

Welcome to RadioLab! We are building a radio station one practical chapter at a time. Before we can make a website or broadcast music, we need a safe place to learn. Our first achievement is a functioning Ubuntu Server virtual machine on Windows.

This chapter follows **49 real screenshots**, numbered `01.png` through `49.png`, taken during our build. The images belong in `images/ch01/` (the binary image pack is prepared separately for upload). The illustrated Word edition contains the screenshots already embedded.

## What we are building

- Windows 11 host computer
- Oracle VirtualBox 7.2.22
- Ubuntu Server 26.04.1 LTS guest
- Virtual machine named `RadioLab`, with 4 GB RAM, 2 virtual CPUs and a 150 GB virtual disk
- Ubuntu hostname `radiolab-01` and example administrator account `web-admin`

Your versions, usernames and resources may differ. Use a dedicated VM, not your live radio server.

## Part 1: Install VirtualBox (screenshots 1–12)

VirtualBox is a program that creates a virtual computer inside your real computer. Windows is the **host**; Ubuntu will be the **guest**.

Download VirtualBox from the [official downloads page](https://<scrubbed-url-domain>/wiki/Downloads), or open PowerShell and run:

```powershell
winget install --id Oracle.VirtualBox --exact --interactive --verbose-logs
```

Our first installation failed. The interactive installer revealed a missing Microsoft Visual C++ runtime. If you encounter that warning, install the supported x64 package from [Microsoft's redistributable page](https://<scrubbed-url-domain>/en-us/cpp/windows/latest-supported-vc-redist) or use:

```powershell
winget install --id Microsoft.VCRedist.2015+.x64 --exact
```

Wait for success, restart Windows if requested, and retry VirtualBox. Screenshots 1–4 capture the prerequisite installation. Screenshots 5–11 capture WinGet, the installer welcome page, a temporary network-disconnection warning, optional Python bindings, and installation progress. Optional Python bindings are not required to run our Ubuntu VM. Screenshot 12 shows the completed VirtualBox Manager.

**Checkpoint:** VirtualBox Manager opens and shows the **New** button.

## Part 2: Create RadioLab (screenshots 13–19)

Download the Ubuntu Server **26.04.1 LTS amd64 live-server ISO** from [Ubuntu Server downloads](https://<scrubbed-url-domain>/download/server). In VirtualBox, choose **New**:

1. Name: `RadioLab`.
2. ISO image: select the downloaded server ISO.
3. OS: Linux / Ubuntu (64-bit).
4. **Uncheck Proceed with Unattended Installation**. We want to learn the manual installer.
5. Allocate **4096 MB RAM**, **2 virtual CPUs**, and a **150 GB virtual disk** for our example. Do not assign resources your host cannot spare. Smaller disks can be adequate for a basic exercise.
6. Review the summary and choose **Finish**.

Screenshot 15 shows the unattended-install credential screen that we deliberately avoid. Screenshots 16–18 show hardware selection and the final summary; screenshot 19 shows the created, powered-off VM.

**Checkpoint:** `RadioLab` appears in VirtualBox Manager with the Ubuntu ISO attached.

## Part 3: Install Ubuntu Server (screenshots 20–38)

Start the VM. On the boot menu select **Try or Install Ubuntu Server**.

1. Choose your language and keyboard layout (screenshots 23–24).
2. Select the standard **Ubuntu Server** installation (25).
3. Check that the virtual network adapter receives a DHCP address (26). Our NAT VM received `10.0.2.15`.
4. Leave proxy blank unless your network requires it (27).
5. Use a working Ubuntu package mirror (28).
6. Select **Use an entire disk** only after confirming the target is the **VM's virtual disk** (29). This action erases the selected disk.
7. Review the proposed LVM layout (30). The initial root filesystem may be smaller than the entire disk; LVM can reserve unallocated space for later expansion.
8. Confirm the destructive action only after checking the disk again (31).
9. Create a local administrator name, hostname and unique password (32). Our example uses `radiolab-01` and `web-admin`; do not copy someone else's password.
10. Ubuntu Pro can be skipped for this learning exercise (33).
11. The screenshot shows **Install OpenSSH server unchecked** (34). We will verify or install SSH later before trying remote login.
12. Skip optional server snaps for now (35).
13. Wait for installation to finish (36–38) and select **Reboot Now**.

**Checkpoint:** Ubuntu boots to the `radiolab-01 login:` prompt.

## Part 4: First login and preparation (screenshots 39–49)

Log in using the account you created (39–41). The text console is normal: Ubuntu Server does not need a desktop to serve websites.

Refresh the package list:

```bash
sudo apt update
```

Enter your own account password at the `sudo` prompt (42–44). Update installed packages when ready:

```bash
sudo apt full-upgrade
```

Our screenshots show UFW firewall rules for SSH, HTTP and HTTPS (45–46). To inspect the firewall:

```bash
sudo ufw status verbose
```

**Important:** A firewall rule does not install the corresponding service. Screenshot 34 did not select OpenSSH. Check it with:

```bash
systemctl status ssh --no-pager
```

If SSH is not installed, do not assume remote access is available. We will handle that in the next stage. Also, VirtualBox's NAT address is not directly reachable from another LAN device without additional network configuration. Do not set up router port forwarding yet.

Screenshots 47–48 show the system upgrade. Screenshot 49 shows `sudo reboot` entered after the upgrade. Wait for the reboot, then log back in.

## End-of-chapter code check

```bash
whoami
hostname
lsb_release -a
ip -br address
sudo apt update
sudo ufw status verbose
systemctl status ssh --no-pager
```

**You have succeeded when:** the VM starts, Ubuntu accepts your login, and `apt update` finishes successfully. Record whether SSH is installed rather than guessing.

## Let's talk about what we learned

- What is the difference between the host and guest computers?
- Why do we install an operating system from an ISO?
- Why must we confirm the disk before erasing it?
- What is the difference between opening a firewall port and running a server?

**Next chapter:** Install Nginx and make the first RadioLab web page, then configure safe access from Windows.

*Screenshots supplied by the RadioLab project author. No synthetic screenshots.*
