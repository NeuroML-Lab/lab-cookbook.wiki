# Software & Environments

This page covers everything you need to get your Python environment, git, and other tools set up on the lab servers. If something doesn't work or you're not sure which path to take, just reach out -- happy to help.
---

## Python environments

You have two solid options for managing Python environments: **Miniconda** (the classic, great for conda-heavy workflows) and **uv** (newer, significantly faster, great for pure-pip workflows). 

---

### Option A: Miniconda

Run this once after your first login:

```bash
# Download the installer
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh -O ~/miniconda.sh

# Run the installer — accept the defaults and say yes to conda init
bash ~/miniconda.sh

# Reload your shell
source ~/.bashrc

# Confirm it works
conda --version
```

Miniconda installs to `~/miniconda3/`, and your environments live under `~/miniconda3/envs/`.

> **Heads up on disk space:** Conda environments can balloon in size. If your home directory starts filling up, install environments directly to `/data` instead:
> ```bash
> conda create --prefix /data/projects/$USER/envs/my-env python=3.10
> conda activate /data/projects/$USER/envs/my-env
> ```

**Creating and using environments:**

```bash
# Create a new env (Python 3.10 is a safe default for most DL work)
conda create -n my-env python=3.10
conda activate my-env

# Install packages — prefer pip inside conda for DL packages
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118
pip install numpy pandas matplotlib

# Save your environment so others (or future you) can reproduce it
pip freeze > requirements.txt
# or for a full conda spec:
conda env export > environment.yml

conda deactivate
```

---

### Option B: uv

[uv](https://github.com/astral-sh/uv) is a fast, modern Python package manager written in Rust. It's a drop-in replacement for `pip` and `venv` and is dramatically faster at resolving and installing packages. I have personally started to transition my workflows built arounf `uv`.

```bash
# Install uv (no sudo needed)
curl -LsSf https://astral.sh/uv/install.sh | sh

# Reload your shell
source ~/.bashrc

# Confirm it works
uv --version
```

**Creating and using a project environment:**

```bash
# Create a new virtual environment in your project directory
cd /data/projects/$USER/my-project
uv venv .venv

# Activate it
source .venv/bin/activate

# Install packages — works just like pip, but much faster
uv pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118
uv pip install numpy pandas matplotlib

# Save dependencies
uv pip freeze > requirements.txt

# Recreate from requirements later
uv pip install -r requirements.txt
```

> **uv + PyTorch tip:** uv resolves dependencies faster than pip, but the PyTorch index URL still needs to be specified explicitly as shown above.

---

## PyTorch and CUDA

The nodes run **CUDA 11.8**. Make sure your PyTorch build matches:

```bash
# Install PyTorch with CUDA 11.8 (works with both pip and uv pip)
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118
```

Verify it sees the GPUs:

```bash
python -c "import torch; print(torch.cuda.is_available()); print(torch.cuda.device_count())"
# Should print: True, then 8
```
---

## Setting up Git and private repositories

Since the servers sit on a non-routable network, you'll need a small proxy config to reach GitHub. Here's the full setup:

### Step 1 — Generate an SSH key (if you don't have one)

```bash
ssh-keygen -t rsa -b 4096 -C "email@example.com"
```

This creates a key pair in `~/.ssh/`: `id_rsa` (private — keep this safe) and `id_rsa.pub` (public — this is what you share).

### Step 2 — Add your public key to GitHub

```bash
cat ~/.ssh/id_rsa.pub
```

Copy the output, then go to **GitHub → Settings → SSH and GPG keys → New SSH key** and paste it in.

### Step 3 — Configure git

```bash
git config --global user.name "Your Name"
git config --global user.email "email@example.com"
git config --global core.sshCommand "ssh -i ~/.ssh/id_rsa"
```

### Step 4 — Set up the UCSD proxy in your SSH config

The servers can't reach GitHub directly - you need to tunnel through UCSD's web proxy. Add the following to `~/.ssh/config` (create the file if it doesn't exist):

```
Host github.com
    User git
    Hostname ssh.github.com
    Port 443
    ProxyCommand socat - PROXY:webproxy.ucsd.edu:%h:%p,proxyport=3128
```

### Step 5 — Test the connection

```bash
ssh -T git@github.com
```

If everything's working, you'll see something like:

```
Hi username! You've successfully authenticated, but GitHub does not provide shell access.
```

### Step 6 — Clone your private repo

```bash
git clone git@github.com:username/private_repo.git
```

That's it! You can now push and pull freely. 

> **Tip:** Clone your repos into `/data/projects/$USER/` — not your home directory — to keep the fast NVMe storage as your working area.

---

## Jupyter notebooks

Run Jupyter on the server and access it in your local browser via SSH port forwarding:

```bash
# On the server (inside your activated env)
jupyter notebook --no-browser --port=8888

# On your local machine (separate terminal)
ssh -N -f -L localhost:8888:localhost:8888 <user-name>@khoslalab-1.ucsd.edu
```

Then open `http://localhost:8888` and use the token printed in the server terminal.
---

## Requesting system-level software

Need something installed system-wide (e.g. a C library or system tool that can't live in a Python env)? Please feel free to email or slack me -- happy to help sort it out!

---
