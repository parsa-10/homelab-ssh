# 🔐 Homelab SSH Setup — Ubuntu 24.04

Secure SSH access to a home lab Ubuntu server using public key authentication. Password login is disabled so only authorized key holders can connect.

---

## 📦 Prerequisites

```bash
sudo apt update && sudo apt upgrade
sudo apt install -y openssh-server ufw
```

---

## 🖥️ Server Setup

### 1. Enable and start SSH

```bash
sudo systemctl enable ssh
sudo systemctl start ssh
sudo systemctl status ssh
```

### 2. Enable firewall and allow SSH

```bash
sudo ufw enable
sudo ufw allow ssh
sudo ufw status
```

### 3. Verify SSH is listening on port 22

```bash
sudo ss -tulnp | grep 22
```

### 4. Find the server's IP address

```bash
ip a
```

---

## 💻 Client Setup (Windows)

### 1. Generate a key pair (PowerShell)

```powershell
ssh-keygen
```

This creates two files in `C:\Users\youruser\.ssh\`:
- `id_ed25519` — your **private key** (never share this)
- `id_ed25519.pub` — your **public key** (this goes on the server)

### 2. Print your public key

```powershell
type C:\Users\youruser\.ssh\id_ed25519.pub
```

Example output:
```
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAI.... youruser@your-pc
```

---

## 🔑 Transfer Public Key to Server

### 1. SSH into the server with password (last time)

```bash
ssh youruser@192.168.x.x
```

### 2. Add your public key to authorized_keys

```bash
ls -a                        # confirm .ssh folder exists
cd .ssh
nano authorized_keys         # paste your public key here, save and exit
```

### 3. Test key-based login

Open a new terminal and SSH in — it should work **without a password prompt**.

---

## 🔒 Disable Password Login

Once key login is confirmed working, disable password authentication:

```bash
sudo nano /etc/ssh/sshd_config
```

Find and change:
```
# PasswordAuthentication yes
PasswordAuthentication no
```

Restart SSH:
```bash
sudo systemctl restart ssh
```

> ⚠️ Make sure your key login works **before** doing this step or you may lock yourself out.

---

## ✅ Verification

```bash
# Check SSH is running
sudo systemctl status ssh

# Check firewall
sudo ufw status

# Check authorized keys
cat ~/.ssh/authorized_keys
```

---

## ✔️ Done

Only users with a valid private key can now SSH into the server. Password guessing attacks are fully blocked.
