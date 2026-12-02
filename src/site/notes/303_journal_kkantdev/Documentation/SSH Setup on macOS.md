---
{"dg-publish":true,"permalink":"/303-journal-kkantdev/documentation/ssh-setup-on-mac-os/","dg-note-properties":{}}
---



**Tags:** #macOS #SSH #VPS #Linux #DevOps #ServerManagement

## Introduction

If you manage multiple VPS servers, such as Oracle Cloud, AWS EC2 or your own home lab, connecting through SSH using a long IP address and private key can become inconvenient.

macOS already includes a built-in SSH client, SSH Agent and Terminal. You don't need to install additional SSH software.

This guide explains how to configure SSH on macOS, including Apple Silicon Macs (M1, M2, M3, M4 and newer).

**Note:** These steps also work on Intel-based Macs.

---

## Step 1. Open Terminal

Open Terminal on your Mac.

1. Press `Command + Space`.
    
2. Search for `Terminal`.
    
3. Press Enter.
    

## Step 2. Create the SSH directory

Run the following commands:

```
mkdir -p ~/.ssh
chmod 700 ~/.ssh
```

Your SSH directory is located at:

```
/Users/YOUR_USERNAME/.ssh/
```

This directory stores your SSH configuration and private keys.

## Step 3. Copy your private SSH key

If you already have a private key, such as `oracle-vps.key`, copy it into your SSH directory.

For example, if your key is in Downloads:

```
cp ~/Downloads/oracle-vps.key ~/.ssh/
```

Set the correct permissions:

```
chmod 600 ~/.ssh/oracle-vps.key
```

**Important:** Never share your private SSH key or upload it to GitHub.

## Step 4. Create the SSH configuration file

Open the SSH configuration file:

```
nano ~/.ssh/config
```

Paste this configuration:

```
Host KKANTDEV
    HostName YOUR_SERVER_IP
    User ubuntu
    Port 22
    IdentityFile ~/.ssh/oracle-vps.key
    IdentitiesOnly yes
```

Replace the following values:

|Setting|Description|
|---|---|
|Host|Your SSH shortcut name|
|HostName|Your VPS public IP or domain|
|User|Your server username|
|Port|Usually 22|
|IdentityFile|Your private key location|

### Example configuration

```
Host KKANTDEV
    HostName 123.456.78.90
    User ubuntu
    Port 22
    IdentityFile ~/.ssh/oracle-vps.key
    IdentitiesOnly yes
```

Save the file:

1. Press `Control + O`.
    
2. Press Enter.
    
3. Press `Control + X`.
    

Set the configuration permissions:

```
chmod 600 ~/.ssh/config
```

## Step 5. Connect to your VPS

Once configured, you don't need to enter the full IP address or specify your private key every time.

Simply run:

```
ssh KKANTDEV
```

SSH will automatically:

- Find your server IP.
    
- Use your configured username.
    
- Load your specified private key.
    
- Connect through port 22.
    

## Step 6. Configure multiple servers (Optional)

You can manage multiple VPS servers using a single SSH configuration file.

Open it:

```
nano ~/.ssh/config
```

Example:

```
Host KKANTDEV
    HostName YOUR_ORACLE_IP
    User ubuntu
    Port 22
    IdentityFile ~/.ssh/oracle-vps.key
    IdentitiesOnly yes

Host AWS
    HostName YOUR_AWS_IP
    User ubuntu
    Port 22
    IdentityFile ~/.ssh/aws.pem
    IdentitiesOnly yes

Host HomeLab
    HostName YOUR_DOMAIN
    User ubuntu
    Port 22
    IdentityFile ~/.ssh/homelab.key
    IdentitiesOnly yes
```

Now connect to any server using its alias:

```
ssh KKANTDEV
ssh AWS
ssh HomeLab
```

You can add as many server configurations as you need.

---

## Step 7. Configure SSH Agent and macOS Keychain

If your private SSH key has a passphrase, macOS can securely store it in your login Keychain.

This means you don't need to enter the passphrase every time you connect.

First, open your SSH configuration:

```
nano ~/.ssh/config
```

Add these settings inside the relevant host configuration:

```
Host KKANTDEV
    HostName YOUR_SERVER_IP
    User ubuntu
    Port 22
    IdentityFile ~/.ssh/oracle-vps.key
    IdentitiesOnly yes
    AddKeysToAgent yes
    UseKeychain yes
```

Save the file.

Now add your private key to the SSH Agent and Keychain:

```
ssh-add --apple-use-keychain ~/.ssh/oracle-vps.key
```

Enter your private key passphrase when prompted.

Check whether your key is loaded:

```
ssh-add -l
```

Your SSH Agent can use the unlocked key, while macOS Keychain can retain its passphrase for future sessions.

**Note:** `UseKeychain` and `--apple-use-keychain` are Apple-specific OpenSSH features.

## Step 8. Disable automatic Keychain integration (Optional)

If you don't want macOS to automatically add your SSH key to the agent or use Keychain for its passphrase, remove these lines from your SSH configuration:

```
AddKeysToAgent yes
UseKeychain yes
```

You can also remove a loaded key from the current SSH Agent:

```
ssh-add -d ~/.ssh/oracle-vps.key
```

To remove all loaded keys from the agent:

```
ssh-add -D
```

Removing a key from the agent does not delete your private key or its saved Keychain entry.

---

## Step 9. Troubleshooting

### Permission denied (publickey)

Check your private key permissions:

```
chmod 600 ~/.ssh/oracle-vps.key
```

Check your SSH configuration:

```
cat ~/.ssh/config
```

### SSH Agent has no identities

Run:

```
ssh-add --apple-use-keychain ~/.ssh/oracle-vps.key
```

Then check:

```
ssh-add -l
```

### Debug SSH connection

If you cannot connect to your server, run:

```
ssh -v KKANTDEV
```

This displays detailed connection information and helps identify authentication or connection problems.

---

## Important SSH Security Practices

- Never share your private SSH key (`.key`, `.pem` or `id_ed25519`).
    
- Never upload private keys to GitHub.
    
- Keep private keys inside `~/.ssh/`.
    
- Use appropriate file permissions (`600` for private keys and `700` for the SSH directory).
    
- Use SSH key authentication instead of password authentication where possible.
    
- Keep macOS and OpenSSH updated.
    
- Use a strong passphrase for private keys.
    

## Final Result

Once configured, managing your VPS servers becomes simple.

Instead of typing:

```
ssh -i ~/.ssh/oracle-vps.key ubuntu@YOUR_SERVER_IP
```

You only need:

```
ssh KKANTDEV
```

**Recommendation:** Use SSH Config + macOS Keychain. It provides a convenient way to manage multiple VPS servers without repeatedly entering private key passphrases.

---

## Quick Reference

|Task|Command|
|---|---|
|Create SSH folder|`mkdir -p ~/.ssh`|
|Set folder permissions|`chmod 700 ~/.ssh`|
|Open SSH config|`nano ~/.ssh/config`|
|Set config permissions|`chmod 600 ~/.ssh/config`|
|Add key to Keychain|`ssh-add --apple-use-keychain ~/.ssh/oracle-vps.key`|
|Check loaded keys|`ssh-add -l`|
|Connect to server|`ssh KKANTDEV`|
|Debug connection|`ssh -v KKANTDEV`|

**End of Guide**