# AutoDoc Linux Installer Script

## Overview
The `install.sh` script is a Bash script designed to automate the installation of AutoDoc on Linux-based systems. It detects the operating system, checks for necessary system packages, creates an isolated virtual environment, installs AutoDoc within that environment, and sets up a symlink for easy execution. The script also provides guidance on adding the installation directory to the system's PATH and notes on installing Ollama for running local models.

## Classes & Types
### None
The script does not define any classes, structs, or interfaces.

## Functions
### `check_and_prompt_sys_packages()`
- **Description**: Checks for and installs necessary system packages based on the detected Linux distribution.
- **Parameters**: None
- **Return Type**: None
- **Exceptions**: None
- **Behavior**: The function detects the Linux distribution and checks for the presence of Python 3, Git, and other required packages. If any packages are missing, it prompts the user to install them using the appropriate package manager (`pacman`, `apt-get`, or `dnf`).

## Dependencies & Integration
The script depends on the following:
- **Python 3**: Required for running the virtual environment and installing AutoDoc.
- **Git**: Required for cloning or updating the AutoDoc repository.
- **System Package Managers**: `pacman` for Arch-based distributions, `apt-get` for Debian/Ubuntu-based distributions, and `dnf` for RHEL/Fedora-based distributions.

The script also depends on the `ollama` command-line tool, which is used to run local models. If `ollama` is not installed, the script provides instructions on how to install it.

## Examples & Notes
### Usage
To run the installation script, execute the following command in a terminal:
```bash
./install.sh
```

### Notes
- **PATH Configuration**: After installation, if `${HOME}/.local/bin` is not in your PATH, you will need to add it manually to your `~/.bashrc` or `~/.zshrc` file.
- **Ollama Installation**: The script provides instructions on how to install Ollama if it is not already installed on your system.

This script ensures a smooth and automated installation process for AutoDoc on Linux systems, making it accessible and user-friendly for users.