<img width="982" height="412" alt="Screenshot 2026-12-15 at 12 12 57 PM" src="https://github.com/user-attachments/assets/3bb1b113-7b45-407d-8842-ef9990bb4222" />

1. Install the tools
Mac: brew install python@3.12 node git, then Docker Desktop (start it once).
Linux (Ubuntu): sudo apt install -y python3 python3-venv python3-pip git, then Node 20+ (for example with nvm) and Docker Engine with Compose.
Windows: in PowerShell as administrator, wsl --install, then restart. Install Docker Desktop and turn on WSL integration for Ubuntu (Settings, Resources). Add the WSL extension to VS Code. Install the tools in Ubuntu as on Linux, and keep the project in your Linux home folder (cd ~), not under /mnt/c.

2.
```git clone https://github.com/termidy/FDE-Bootcamp.git
cd FDE-Bootcamp
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt -r sandbox/requirements.txt
(cd widget && npm ci)
cp .env.example .env && cp sandbox/.env.example sandbox/.env
docker compose -f sandbox/systems/compose.yaml up -d
python doctor.py

```
