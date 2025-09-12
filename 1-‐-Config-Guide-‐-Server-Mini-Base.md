# Rocky Linux 9.5 Server Mini Baseline Configuration


***

### Initial configuration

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
sudo dnf install nano -y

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
#login as root

sudo dnf -y update
systemctl stop firewalld
systemctl disable firewalld
```
* _Snapshot 1 (clone point)_

### Add a new sudo user (wheel group)
```bash
sudo adduser your_new_username
sudo passwd your_username
sudo usermod -aG wheel your_new_username
```
### Change hostname
```bash
sudo hostnamectl  --static hostname "kickass-workstation"
#OR
sudo hostnamectl set-hostname <new-hostname>

sudo reboot
```
* _Snapshot_


***
