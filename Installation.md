# Installation Guide

## Prerequisites

*   **OS**: Linux (Fedora, Ubuntu, Debian, Arch, etc.)
*   **Python**: 3.8 or newer
*   **Camera**: A functional webcam (IR recommended but RGB works fine)
*   **Dependencies**: `python3-venv`, `tpm2-tools` (optional, for TPM support)

## Quick Install

1.  **Clone the repository**:
    ```bash
    git clone https://github.com/rexackermann/linux-hello.git
    cd linux-hello
    ```

2.  **Run the installer**:
    ```bash
    ./install.sh
    ```

    This script will:
    *   Create a virtual environment (`venv/`)
    *   Install Python dependencies
    *   Create the default configuration (`~/.config/face-auth/config.yaml`)
    *   Install systemd user services for the monitoring daemon

3.  **Add to PATH**:
    The installer creates a symlink in `~/.local/bin`. Ensure this is in your PATH:
    ```bash
    export PATH="$HOME/.local/bin:$PATH"
    ```

## Post-Installation Setup

### 1. Test your Camera
Run the camera test tool to confirm your device is detected:
```bash
face-auth camera-test
```

### 2. Enroll your Face
```bash
face-auth enroll
```
Follow the prompts to capture face samples.

### 3. Verify
```bash
face-auth test
```

## Uninstallation

To remove Linux Hello:
```bash
# Remove user data and config
rm -rf ~/.local/share/face-auth/
rm -rf ~/.config/face-auth/

# Remove the binary link
rm ~/.local/bin/face-auth

# (Optional) If you installed PAM module
cd pam/ && sudo ./uninstall_pam.sh
```
