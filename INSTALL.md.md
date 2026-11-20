# AutoDoc Installation Guide

## Overview
This document provides detailed instructions for installing AutoDoc on various Linux distributions, including Arch Linux, Debian, and Ubuntu. It also includes guidance on installing Ollama for local model inference and enabling GPU acceleration on Linux.

## Classes & Types
No classes, structs, or interfaces are defined in this file.

## Functions
No standalone functions are defined in this file.

## Dependencies & Integration
The installation guide does not explicitly list dependencies. However, it assumes the following:
- `python3`, `python3-pip`, `python3-venv`, and `git` are installed on the target system.
- `pipx` is used for installing AutoDoc in an isolated environment, which is a common practice for Python applications.

## Examples & Notes
### Installing AutoDoc
To install AutoDoc on Arch Linux, Debian, or Ubuntu, follow the steps outlined in the guide. The recommended method is to use the automated one-step installer script provided in the `install.sh` file.

### Installing Ollama
To use local models with AutoDoc, Ollama must be installed. The guide provides a script to install Ollama and instructions on how to pull the 8GB-optimized coding model.

### Enabling GPU Acceleration
For GPU acceleration, ensure the appropriate drivers and libraries are installed. The guide provides instructions for Nvidia and AMD GPUs.

### Verifying Installation
After installation, ensure that the `~/.local/bin` directory is included in your `PATH` and that the `autodoc` command is available. Running `autodoc --help` should display the help menu, confirming that AutoDoc is installed correctly.

## Usage Example
```bash
# Install AutoDoc using the one-step installer
cd autodoc
./install.sh

# Verify installation
export PATH="$HOME/.local/bin:$PATH"
autodoc --help
```

This guide provides a comprehensive and detailed approach to installing AutoDoc on various Linux distributions, ensuring a smooth setup for users.