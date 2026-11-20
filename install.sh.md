# AutoDoc Installation Script for Linux

## Overview
This Bash script automates the installation of AutoDoc on Linux distributions, ensuring all necessary system packages and dependencies are installed, and setting up an isolated virtual environment for AutoDoc. It also creates a symlink to the AutoDoc binary in the user's PATH.

## Classes & Types
### None
This script does not contain any classes, structs, or interfaces.

## Functions
### `check_and_prompt_sys_packages`
- **Description**: Checks for and installs missing system packages required for AutoDoc.
- **Parameters**: None
- **Return Type**: None
- **Behavior**:
  - Detects the Linux distribution.
  - Checks for missing packages (`python3`, `git`, `python3-venv`, `python3-pip`).
  - Installs missing packages using the appropriate package manager (`pacman`, `apt-get`, `dnf`).

## Dependencies & Integration
- **System Packages**: The script depends on system packages such as `python3`, `git`, `python3-venv`, and `python3-pip`.
- **Python Dependencies**: The script installs AutoDoc and its dependencies within a virtual environment.

## Examples & Notes
To run the script, execute:
```bash
./install.sh
```

After installation, you can run AutoDoc using:
```bash
autodoc --help
```

**Note**: Ensure that `~/.local/bin` is added to your PATH if it's not already included. You can add the following line to your `~/.bashrc` or `~/.zshrc`:
```bash
export PATH="$HOME/.local/bin:$PATH"
```

**Ollama Notice**: If Ollama is not installed, you can install it using the provided curl command.