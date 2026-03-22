NodeSniff Agent – Raspberry Pi Installation
1. System preparation
sudo apt update
sudo apt upgrade
sudo apt install -y python3 python3-pip python3-venv git
2. Clone repository
git clone https://github.com/nodesniff/nodesniff-linux-agent.git
cd nodesniff-linux-agent
3. Create virtual environment
python3 -m venv venv
source venv/bin/activate
4. Install dependencies
pip install -r requirements.txt
5. Create system user
sudo useradd --system --no-create-home --shell /usr/sbin/nologin nodesniff
6. First run (bootstrap)
sudo ./nsagent.py

Creates:

/etc/nodesniff/nsconfig.yaml
/etc/nodesniff/nsagent.token
installs agent to /usr/lib/nodesniff
7. Add company token
sudo nano /etc/nodesniff/nsagent.token

Paste your company key.

8. Register and send first metrics
sudo ./nsagent.py

Expected:

Registration successful
Metrics sent successfully
9. Set permissions
sudo mkdir -p /var/log/nodesniff

sudo chown -R nodesniff:nodesniff /etc/nodesniff
sudo chown -R nodesniff:nodesniff /usr/lib/nodesniff
sudo chown -R nodesniff:nodesniff /var/log/nodesniff

sudo chmod 750 /var/log/nodesniff

sudo touch /var/log/nodesniff/nsagent.log
sudo chown nodesniff:nodesniff /var/log/nodesniff/nsagent.log
sudo chmod 640 /var/log/nodesniff/nsagent.log
10. Install as systemd service
sudo ./nsagent.py --service
sudo systemctl daemon-reload
sudo systemctl enable --now nodesniff-agent
11. Verify
systemctl status nodesniff-agent
ps aux | grep nsagent

Expected:

Active: active (running)
User=nodesniff
Debug
journalctl -u nodesniff-agent -n 50 --no-pager