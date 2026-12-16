# Chapter 1: Let's Make a Web Server

Welcome to **RadioLab**. We're going to build an internet radio station from the ground up, learning what every part does as we go. Our first milestone is simple: **serve a web page from an Ubuntu Server**.

This chapter deliberately stops before installing Icecast, Liquidsoap, or the radio application. First we need a reliable home for the project.

## What you'll build

An Ubuntu Server running Nginx, displaying your own RadioLab welcome page to another device on your local network.

## Before you begin

- A spare computer or virtual machine for learning, **not your production radio server**.
- Ubuntu Server 24.04 LTS installed, with an administrator account and internet access.
- A second device on the same local network to test the page.
- Terminal access to Ubuntu, either directly or through SSH.

> **Safety:** Use a dedicated learning VM or server. Do not copy passwords, certificates, music, or configuration secrets from L8Nite TX. Keep this first web server on your private network; public exposure and HTTPS come later.

## Step 1: Meet your server

Sign in to Ubuntu and run:

```bash
whoami
hostname
ip -br address
```

Write down your server's LAN IP address. Ignore `127.0.0.1` and any addresses belonging to disconnected interfaces.

**Pause and discuss:** What is a server? What is an IP address? Why does the server need its own address?

## Step 2: Update Ubuntu

```bash
sudo apt update
sudo apt upgrade
```

Read the proposed changes before confirming. Restart if Ubuntu indicates a reboot is needed, then sign back in.

**Checkpoint:** `sudo apt update` completes without repository errors.

## Step 3: Install Nginx

```bash
sudo apt install nginx
sudo systemctl enable --now nginx
sudo systemctl status nginx --no-pager
```

Look for `active (running)`.

**Pause and discuss:** What does Nginx do? What is a service? Why do we enable it at startup?

## Step 4: Check the firewall

```bash
sudo ufw status
```

If UFW is active and you connect over SSH, first ensure SSH is allowed:

```bash
sudo ufw allow OpenSSH
```

Then allow HTTP:

```bash
sudo ufw allow 'Nginx HTTP'
```

Do **not** enable UFW or change remote firewall rules blindly if you are unsure how you access the server. Avoid port forwarding on your router at this stage.

## Step 5: Make your first RadioLab page

Create a simple HTML page:

```bash
sudo tee /var/www/html/index.html > /dev/null <<'HTML'
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>RadioLab | First Transmission</title>
  <style>
    body { margin: 0; min-height: 100vh; display: grid; place-items: center;
           background: #101b30; color: #f1f7ff; font: 1.1rem system-ui, sans-serif; }
    main { max-width: 36rem; padding: 2rem; text-align: center; }
    h1 { color: #6de4ed; font-size: clamp(2rem, 7vw, 4rem); }
  </style>
</head>
<body>
  <main>
    <h1>RadioLab</h1>
    <p>Our web server is on air!</p>
    <p>Chapter 1 complete. The station starts here.</p>
  </main>
</body>
</html>
HTML
```

Test locally:

```bash
curl -I http://<scrubbed-url-domain>
```

You should see an HTTP response beginning with `HTTP/1.1 200 OK` (the protocol version may vary).

On your second device, open `http://<scrubbed-url-domain>/%60, replacing the placeholder with the address you recorded in Step 1.

## Completed code check

Compare `/var/www/html/index.html` with the HTML in Step 5. You should see:

- The **RadioLab** heading.
- The message **Our web server is on air!**
- A dark blue page with a cyan heading.
- The page loading from another device on your local network.

If the page does not load, check the IP address, `systemctl status nginx`, and the firewall before changing anything else.

## Make it yours

Change the welcome message or colours, refresh the browser, and see your edit appear. That's your first small web deployment.

## What we learned

Ubuntu runs our server. Nginx serves a webpage. A browser requests it over HTTP. This is the foundation for our future radio player and control interface.

## Before Chapter 2

Let's discuss how the learner is running Ubuntu: a VM, a spare PC, or a hosted server. We'll tailor the next chapter to that choice rather than racing ahead.
