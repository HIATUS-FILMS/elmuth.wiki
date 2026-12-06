# Prerequisites

- [ffplayout](https://github.com/ffplayout/ffplayout) engine up and running. **elmuth** acts as a management interface and scheduler; it communicates with **ffplayout** via its API.
- Linux server (recommended) with `systemd`, `curl`, `tar`, and Python 3.14+ (`python3 -m venv` available). You can check your current Python version in terminal:
```bash
python3 --version
```
- Git installed on your system if you prefer cloning the repository or running from source.

# Method 1: One-Line Installer (Linux + systemd)

For a quick setup on a Linux machine where **ffplayout** is already running, download and run the installer script:

```bash
curl -fsSL https://raw.githubusercontent.com/HIATUS-FILMS/elmuth/main/install.sh | sudo bash
```

Or run `install.sh` directly if you already have a local copy or release archive:

```bash
chmod +x install.sh
sudo ./install.sh
```

This installs **elmuth** into `/opt/elmuth`, sets up an isolated `venv`, installs `requirements.txt`, preserves existing `settings/` and `databases/` on updates, and registers the `elmuth` `systemd` service.

Check that the service is running:

```bash
systemctl status elmuth
```

# Method 2: Manual Setup (From Source)

If you want to run **elmuth** manually without the installer script:

## Step 1: Clone the Repository

Clone the **elmuth** repo and navigate to the project directory:

```bash
git clone https://github.com/HIATUS-FILMS/elmuth.git
cd elmuth
```

## Step 2: Initialise a Virtual Environment

It is recommended to use a Python virtual environment to keep dependencies isolated:

- Linux :
```bash
python3 -m venv venv
source venv/bin/activate
```

- Windows :
```bash
python -m venv venv
.\venv\Scripts\Activate.ps1
```

## Step 3: Install Dependencies

Install all required Python packages via pip:

```bash
pip install -r requirements.txt
```

## Step 4: Launch Elmuth

Run the main application script:

```bash
python3 main.py
```

By default, the web interface starts on http://**IP_ADDRESS**:8080

# Initial Setup Wizard

On first launch, navigate to the setup page in your web browser:

`http://IP_ADDRESS:8080/setup`