# Account Requests & Onboarding

This page explains how new lab members request server access and what to do once an account is created.

---

## Requesting an account

All account requests must be sent by email to **chkapoor@ucsd.edu**. Please use the template below — incomplete requests will be delayed.

### Email template

```
To: chkapoor@ucsd.edu
Subject: Server Account Request — [Your Full Name]

Hi Chaitanya,

I'm a new [PhD student / postdoc / rotation student / visiting researcher] in the lab,
starting on [start date]. I'd like to request access to the lab servers.

Thanks,
[Your name]
```

> **Note:** Account creation typically takes 1 day. Your username and password are identical to your UCSD AD login credentials.

---

## First login

Once your account is ready, SSH into either node:

```bash
ssh <your-username>@khoslalab-1.ucsd.edu
# or
ssh <your-username>@khoslalab-2.ucsd.edu
```
Note that you need to be present on a UCSD network to be able to login to the servers. For off-campus access, you would need to use a VPN.

### Setting up SSH keys (recommended)

Note that this step is largely prescriptive, and again, not necessary. Password-based SSH works but key-based auth is generally faster and more secure. On your local machine:

```bash
# Generate a key if you don't have one
ssh-keygen -t ed25519 -C "your-email@ucsd.edu"

# Copy your public key to the server
ssh-copy-id <your-username>@khoslalab-1.ucsd.edu
ssh-copy-id <your-username>@khoslalab-2.ucsd.edu
```

### SSH config shortcut (optional)

This is mostly a personal nitpick, since I like to use aliases. Feel free to skip these! 

Add this to `~/.ssh/config` on your local machine for convenience:

```
Host khosla1
    HostName khoslalab-1.ucsd.edu
    User <your-username>
    IdentityFile ~/.ssh/id_ed25519

Host khosla2
    HostName khoslalab-2.ucsd.edu
    User <your-username>
    IdentityFile ~/.ssh/id_ed25519
```

Then you can simply run `ssh khosla1` instead of the full command.

---

## Onboarding checklist

Complete these steps after your account is created:

- [ ] SSH into both nodes and confirm login works
- [ ] Install Miniconda in your home directory (see [Software & Environments](Software-and-Environments))
- [ ] Familiarise yourself with the filesystem layout (see [Filesystems & Storage](Filesystems-and-Storage))
- [ ] Confirm you can see GPUs: `nvidia-smi`
- [ ] Read the [Dataset Management](Dataset-Management) page before storing any data

---

