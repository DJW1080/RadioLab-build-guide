# Chapter 1: Our First Step — Installing VirtualBox on Windows

Before we build a radio station, we need somewhere safe to experiment. We'll use **Oracle VirtualBox** to run an Ubuntu Server virtual machine on our Windows computer. That way, we can learn, make mistakes, and rebuild without touching a live station.

This chapter uses **real screenshots from our Windows 11 / VirtualBox 7.2.22 build**. The exact appearance of the installer may differ on your computer. Screenshots are being prepared for the repository; the numbered captions below match the supplied screenshot pack.

## What you'll achieve

At the end, **Oracle VirtualBox Manager** should open successfully, ready for us to create our first Ubuntu Server VM. We are **not installing Ubuntu yet**.

## Step 1 — Choose how to install

You can download VirtualBox from the [official VirtualBox downloads page](https://<scrubbed-url-domain>/wiki/Downloads) and run the Windows installer. Or, if you want to learn a useful Windows command, open PowerShell and use Windows Package Manager (`winget`):

```powershell
winget install --id Oracle.VirtualBox --exact --interactive
```

`winget` finds a package, downloads its installer and launches it. The example build selected VirtualBox **7.2.22**. Your version may be different.

**Figure 1 — PowerShell launching the installer:** `images/ch01/01-winget-launch.png`.

### When our first attempt failed

In our actual build, the download finished and its installer hash was verified, but VirtualBox returned **exit code 1**. A second attempt with `--scope machine` also failed. That code alone did not identify the cause.

Running the installer interactively revealed the useful message: **VirtualBox needed the Microsoft Visual C++ 2019 Redistributable package**.

If you see the same message, install the current supported x64 Visual C++ runtime from [Microsoft](https://<scrubbed-url-domain>/en-us/cpp/windows/latest-supported-vc-redist), or use:

```powershell
winget install --id Microsoft.VCRedist.2015+.x64 --exact
```

Wait for the dependency installer to finish successfully. Restart Windows if requested, then retry the VirtualBox installation. Don't assume that a command typed into PowerShell has completed successfully until you see its result.

**Figure 2 — Dependency command entered:** `images/ch01/02-vcredist-command.png`.

> **Troubleshooting lesson:** An error code is a clue, not a complete diagnosis. Read the installer dialog before guessing. If installation still fails, use `--verbose-logs` and consult [Microsoft's WinGet troubleshooting guide](https://<scrubbed-url-domain>/en-us/windows/package-manager/winget/troubleshooting).

## Step 2 — Run the installer interactively

For our documented attempt, we used:

```powershell
winget install --id Oracle.VirtualBox --exact --interactive --verbose-logs
```

The command verified the installer hash and launched the setup wizard.

**Figure 3 — WinGet starting the package installation:** `images/ch01/03-winget-installing.png`.

**Figure 4 — VirtualBox welcome screen:** `images/ch01/04-installer-welcome.png`.

Read the welcome screen and select **Next**.

## Step 3 — Read the network warning

VirtualBox warned that the network could be disconnected temporarily while it installed its networking components. Save any online work and finish calls or downloads before continuing. Select **Yes** when you are ready.

**Figure 5 — Network disconnection warning:** `images/ch01/05-network-warning.png`.

## Step 4 — Understand optional Python bindings

The installer displayed a **Missing Dependencies** message about the Python Core package and `win32api` bindings. This concerns **optional VirtualBox Python bindings**, not the Ubuntu Server VM we are about to build. We can continue without setting up those optional bindings; choose **Yes** to continue when that dialog offers the choice.

**Figure 6 — Optional Python bindings warning:** `images/ch01/06-python-bindings.png`.

## Step 5 — Install VirtualBox

On **Ready to Install**, select **Install**. Wait while the installer registers its components. Do not close it midway through the installation.

**Figure 7 — Ready to Install:** `images/ch01/07-ready-to-install.png`.

**Figure 8 — Installation progress:** `images/ch01/08-install-progress.png`.

Finish the wizard when prompted.

## Step 6 — Open VirtualBox Manager

Launch **Oracle VirtualBox Manager** from the Start menu or desktop shortcut. Our actual screenshot shows the welcome screen, the **New** button and a choice between **Basic Mode** and **Expert Mode**. For this beginner guide, choose **Basic Mode** if prompted.

**Figure 9 — VirtualBox Manager ready:** `images/ch01/09-virtualbox-manager.png`.

## Completed check

- [ ] VirtualBox Manager opens without an installation error.
- [ ] The **New** button is visible.
- [ ] No VM has been created yet.

**Congratulations!** We've installed the tool that will hold our learning server. In the next section we'll download the Ubuntu Server ISO and create the virtual machine together.

## Let's talk about it

1. What's the difference between your Windows computer (the *host*) and the Ubuntu machine we'll create (the *guest*)?
2. Why might VirtualBox briefly disconnect the network during installation?
3. What did the missing-dependency error teach us about troubleshooting?

## Screenshot credits

Real screenshots supplied by the RadioLab project author for this build. No synthetic screenshots. The screenshot pack is awaiting binary upload to the repository.
