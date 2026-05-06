# Account Requests & Onboarding

Welcome to the lab! Getting set up on the servers is pretty straightforward -- this page walks you through everything from requesting an account to your first successful login.

---

## 1. Requesting an account

Send an email to **[chkapoor@ucsd.edu](mailto:chkapoor@ucsd.edu)**. Accounts are usually created within 1–2 days.

---

## 2. First login

Once your account is created, you should be able to login using your UCSD AD credentials. Both nodes share the same credentials, so you can log into either one:

```bash
ssh <username>@khoslalab-1.ucsd.edu
ssh <username>@khoslalab-2.ucsd.edu
```

> **Off campus?** Both nodes are only reachable from the UCSD network. Connect to the [UCSD VPN](https://blink.ucsd.edu/technology/network/vpn/index.html) first if you're working remotely.
--

## 3. New member checklist

Here's a quick checklist to get fully set up. Try to knock these out in your first session:

- [ ] Log in to both nodes and confirm access
- [ ] Set up Miniconda or `uv` in your home directory (see [Software & Environments](Software-and-Environments))
- [ ] Set up git and the GitHub SSH proxy (see [Software & Environments](Software-and-Environments#setting-up-git-and-private-repositories))
- [ ] Read the [Filesystems & Storage](Filesystems-and-Storage) page — knowing where to put things will save you headaches later
- [ ] Skim the [ground rules](Home#a-few-ground-rules) on the Home page

---

