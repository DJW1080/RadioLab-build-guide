# Chapter 1, Part A: Build Our Ubuntu Server in VirtualBox

**Goal:** Start with no virtual machine and finish with a working Ubuntu Server login. We will install Nginx in [Part B](01-lets-make-a-web-server.md) only after this works.

This is a follow-along draft. The author will perform each step and supply real screenshots. Screenshot markers below are placeholders, not captured images.

## 1. What you need

- A computer capable of running VirtualBox with hardware virtualization available.
- Enough free resources for a VM. Our **suggested lab allocation** is 2 virtual CPUs, 4 GB RAM, and a 30 GB dynamically allocated virtual disk. Reduce the allocation if your host cannot spare that much; do not allocate all your host's memory.
- Internet access and permission to install software.

We are targeting **Ubuntu Server 24.04 LTS (64-bit Intel/AMD)** for consistency with the L8Nite TX reference build. Other host architectures may need different guest images or virtualization software.

## 2. Download VirtualBox

Open the [official VirtualBox downloads page](https://<scrubbed-url-domain>/wiki/Downloads). Choose the installer for your computer's operating system and install it using the installer prompts. Restart the host if requested.

**Screenshot wanted:** VirtualBox Manager open for the first time (`images/ch01/01-virtualbox-manager.png`).

**Talk about it:** What is a virtual machine? What is the difference between the host computer and the guest operating system?

## 3. Download Ubuntu Server

Download the **Ubuntu Server 24.04 LTS live-server ISO** for AMD64 from the [official Ubuntu 24.04 releases](https://<scrubbed-url-domain>/24.04/). Choose the *server* image, not the desktop image. Keep the `.iso` file in a folder you can find.

**Screenshot wanted:** Downloaded ISO filename visible (`images/ch01/02-ubuntu-iso.png`).

**Talk about it:** An ISO is an installation image, like a virtual installation disc.

## 4. Create the VM

1. Open VirtualBox Manager and select **New**.
2. Name the VM `RadioLab-Ubuntu-Server`.
3. Select the downloaded Ubuntu Server ISO.
4. If offered, **skip unattended installation** so we can follow and photograph the Ubuntu installer ourselves.
5. Set **2 virtual CPUs**, **4096 MB RAM**, and a **30 GB dynamically allocated virtual disk** as our suggested starting point.
6. Leave networking at **NAT** for this first installation. We will deliberately configure access from the host or LAN before the Nginx test.
7. Review the settings and create the VM. The VirtualBox screens can differ between releases.

**Screenshots wanted:** VM name and ISO selection (`images/ch01/03-vm-creation.png`); RAM, CPU, and disk (`images/ch01/04-vm-resources.png`).

**Safety:** Verify the disk you are about to erase belongs to the **new virtual machine**, not your physical computer. Do not run these steps on the live L8Nite TX server.

## 5. Install Ubuntu Server

1. Start the new VM and choose **Try or Install Ubuntu Server** when prompted.
2. Select language and keyboard layout.
3. Keep the default network configuration if it receives an address via DHCP.
4. Use the guided storage option for the **VM's virtual disk only**.
5. Create a local administrator account and set a unique password. Do not publish the password in screenshots.
6. Choose a hostname such as `radiolab`.
7. Optionally select **Install OpenSSH server** so we can learn remote administration later. If unsure, we can add it after installation.
8. Finish installation, reboot, and remove/eject the installer ISO if prompted.
9. Log in at the Ubuntu Server text console.

**Screenshots wanted:** Installer welcome (`images/ch01/05-installer.png`); storage summary with no personal details (`images/ch01/06-storage.png`); final login prompt (`images/ch01/07-login.png`).

## 6. Our first completed check

After login, enter:

```bash
whoami
hostname
lsb_release -a
ip -br address
```

Check that the username is yours, the hostname matches your choice, and Ubuntu Server is installed. Networking may show a private NAT address; this is expected for now.

**Screenshot wanted:** Terminal results with usernames/IP addresses reviewed for privacy (`images/ch01/08-first-check.png`).

## Stop here and discuss

Before proceeding to Nginx, confirm:

- [ ] VirtualBox starts the VM successfully.
- [ ] Ubuntu Server boots from the virtual disk.
- [ ] You can log in.
- [ ] The commands above work.

Next: [Chapter 1, Part B: Let's Make a Web Server](01-lets-make-a-web-server.md).

### References

- [Oracle VirtualBox: Creating a New Virtual Machine](https://<scrubbed-url-domain>/en/virtualization/virtualbox/7.2/user/create-vm.html)
- [Ubuntu: Install Ubuntu Server](https://<scrubbed-url-domain>/os/docs/latest/tutorial/install-ubuntu/install-ubuntu-server/)
