# Rocky Linux 9.5 Server Mini Baseline Configuration

```bash
sudo dnf update -y

# Add epel repository
sudo dnf -y install epel-release
cd /usr/bin
sudo crb enable

# Generate cache
sudo dnf makecache

sudo dnf install btop -y
sudo dnf install tree -y

sudo dnf install net-tools -y
sudo dnf -y install NetworkManager NetworkManager-tui

# Install Webmin
# https://webmin.com/download/
curl -o webmin-setup-repo.sh https://raw.githubusercontent.com/webmin/webmin/master/webmin-setup-repo.sh
su
sh webmin-setup-repo.sh
sudo dnf install webmin usermin
https://<Your-Server-IP>:10000
#turn off firewall

sudo dnf -y update
systemctl stop firewalld
systemctl disable firewalld
```