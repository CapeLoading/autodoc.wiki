# Linux Installation Guide for AutoDoc

This guide provides tested, distribution-specific instructions for installing AutoDoc on **Arch Linux**, **Debian**, and **Ubuntu**, fully compliant with modern Linux packaging policies (**PEP 668** `externally-managed-environment`).

## Installation Methods

### Automated One-Step Installer (Recommended)

AutoDoc includes an installer script that auto-detects your distribution, checks prerequisites, creates an isolated environment in `~/.local/share/autodoc/venv`, and links the executable to `~/.local/bin/autodoc`:

```bash
cd autodoc
./install.sh
```

### Distribution-Specific Manual Instructions

#### Arch Linux / Manjaro / EndeavourOS

On Arch Linux, the base python package includes `venv`, but system-wide pip is protected:

```bash
# 1. Install prerequisites with pacman
sudo pacman -S --needed python python-pip git

# 2. Recommended: Install via pipx (isolated CLI tools)
sudo pacman -S --needed python-pipx
pipx install /path/to/autodoc

# --- OR via virtual environment ---
python3 -m venv ~/.local/share/autodoc/venv
~/.local/share/autodoc/venv/bin/pip install -e /path/to/autodoc
mkdir -p ~/.local/bin
ln -sf ~/.local/share/autodoc/venv/bin/autodoc ~/.local/bin/autodoc
```

#### Debian 12 (Bookworm) / Debian 11

On Debian, `python3-venv` is packaged separately and must be explicitly installed:

```bash
# 1. Update and install system dependencies
sudo apt-get update
sudo apt-get install -y python3 python3-pip python3-venv git

# 2. Recommended: Install via pipx
sudo apt-get install -y pipx
pipx ensurepath
pipx install /path/to/autodoc

# --- OR via virtual environment ---
python3 -m venv ~/.local/share/autodoc/venv
~/.local/share/autodoc/venv/bin/pip install --upgrade pip
~/.local/share/autodoc/venv/bin/pip install -e /path/to/autodoc
mkdir -p ~/.local/bin
ln -sf ~/.local/share/autodoc/venv/bin/autodoc ~/.local/bin/autodoc
```

#### Ubuntu (24.04 LTS / 22.04 LTS / 20.04)

Ubuntu 23.04+ strictly enforces PEP 668:

```bash
# 1. Update and install required system packages
sudo apt update
sudo apt install -y python3 python3-pip python3-venv git

# 2. Recommended: Install via pipx
sudo apt install -y pipx
pipx ensurepath
pipx install /path/to/autodoc

# --- OR via manual venv ---
python3 -m venv ~/.local/share/autodoc/venv
~/.local/share/autodoc/venv/bin/pip install --upgrade pip
~/.local/share/autodoc/venv/bin/pip install -e /path/to/autodoc
mkdir -p ~/.local/bin
ln -sf ~/.local/share/autodoc/venv/bin/autodoc ~/.local/bin/autodoc
```

## Installing Ollama (For Local 8GB VRAM Inference)

To use local models (`qwen2.5-coder:7b`, `llama3.1:8b`), install Ollama on any Linux distro:

```bash
# Official Linux install script
curl -fsSL https://ollama.com/install.sh | sh

# Pull the 8GB-optimized coding model (~4.7GB download)
ollama pull qwen2.5-coder:7b
```

### Enabling GPU Acceleration on Linux
- **Nvidia GPUs**: Ensure `nvidia-driver` / `cuda` is installed. Ollama will automatically use NVidia CUDA.
- **AMD GPUs**: Ensure `rocm` is installed. Ollama supports ROCm out of the box on Linux.

## Verifying the Installation

Make sure `~/.local/bin` is in your `PATH`:

```bash
# Add to ~/.bashrc or ~/.zshrc if not present:
export PATH="$HOME/.local/bin:$PATH"
```

Verify `autodoc` runs:
```bash
autodoc --help
```